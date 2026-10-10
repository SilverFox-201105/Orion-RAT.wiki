# Plugin Development

Orion's plugin system lets you extend the operator console (server) and the client agent without touching the core source. This guide covers the available interfaces, the two deployment shapes, and the pitfalls that cause most failures.

> Frameworks: server plugins target **net9.0-windows**, client plugins target **net48**. `Orion.Common` is multi-targeted.

## 1. The interfaces

Only three interfaces are part of the public plugin contract:

| Interface | Assembly / namespace | Framework | Runs where | Purpose |
|---|---|---|---|---|
| `IServerPlugin` | Orion / `Orion.Server.Plugins` | net9.0-windows | server process | extend the console: menus, commands, results |
| `IUIExtensionPlugin` | Orion / `Orion.Server.Plugins` | net9.0-windows | server process | extend the console **UI** (inherits `IServerPlugin`, adds UI hooks) |
| `IUniversalPlugin` | Orion.Common / `Orion.Common.Plugins` | net48 | client process | do the real work on the target machine |

### Deployment shapes (from `plugin.json`)

A plugin is described by `plugin.json`, whose `server[]` and `client[]` arrays decide which halves are included:

| Shape | `server[]` | `client[]` | Notes |
|---|---|---|---|
| Server-only | has entries | `[]` | extends the console only |
| Client-only | `[]` | has entries | the DLL **must end in `.Client.dll`** |
| Two-half | has entries | has entries | server provides the UI entry point, client provides the executor |

If both arrays are empty, the plugin manager hides the plugin.

## 2. Server plugin (`IServerPlugin`)

```csharp
public interface IServerPlugin
{
    string Name { get; }
    Version Version { get; }
    string Description { get; }
    string Type { get; }
    void Initialize(IServerContext context);
    bool AutoLoadToClients => false;   // has a default; override if needed
}
```

Contract: `public`, non-abstract, **public parameterless constructor**.

### Project file

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net9.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>disable</Nullable>
    <LangVersion>latest</LangVersion>
    <AssemblyName>MyPlugin</AssemblyName>
    <RootNamespace>MyPlugin</RootNamespace>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <OutputPath>bin\</OutputPath>
    <GenerateDependencyFile>false</GenerateDependencyFile>
  </PropertyGroup>
  <ItemGroup>
    <!-- The server assembly is Orion.dll, NOT Orion.Server.dll. -->
    <Reference Include="Orion">
      <HintPath>libs\Orion.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Orion.Common">
      <HintPath>libs\Orion.Common.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
</Project>
```

> Place a `libs\` folder next to the project and copy the **contract** assemblies `Orion.dll` and `Orion.Common.dll` from the developer SDK's `Libs-Contract\` directory (metadata only, no implementation). Never substitute the real runtime `Orion.dll` / `Orion.Common.dll` from the running directory — those contain the full implementation and would leak core source.

### plugin.json

```json
{
  "name": "MyPlugin",
  "version": "1.0.0",
  "description": "My plugin",
  "subfolder": "MyPlugin",
  "server": [ "MyPlugin.dll" ],
  "client": []
}
```

> **Bump `version` whenever functionality changes.** The server caches distribution state by `PluginId:Version`; an unchanged version will not be re-pushed to already-online clients.

### Minimal implementation

```csharp
using System;
using System.Collections.Generic;
using System.Windows.Forms;
using Orion.Server.Networking;
using Orion.Server.Plugins;

namespace MyPlugin
{
    public sealed class MyPluginMain : IServerPlugin, IDisposable
    {
        private IServerContext _context;

        public string Name => "My Plugin";
        public Version Version => new Version(1, 0, 0, 0);
        public string Description => "Minimal server plugin";
        public string Type => "Tool";

        public void Initialize(IServerContext context)
        {
            _context = context;
            _context.AddClientContextMenuItem("Click me", OnClick);
            _context.AddClientContextMenuItemPath(@"My Plugin\Submenu", "Item", OnClick);
            _context.Log($"[{Name}] loaded");
        }

        private void OnClick(IReadOnlyList<Client> clients)
        {
            _context.Log($"selected {clients?.Count ?? 0} client(s)");
        }

        public void Dispose() => _context = null;
    }
}
```

### `IServerContext` quick reference

```csharp
Form MainForm { get; }              // main form; use BeginInvoke for cross-thread UI
OrionServer Server { get; }         // .ConnectedClients -> Client[]
void Log(string message);
void AddClientContextMenuItem(...); // 6 overloads: grouping / icon support
void AddClientContextMenuItemPath(string path, string text, Action<IReadOnlyList<Client>> onClick);
void ApplyTheme(Action<Form> apply);
void ClearPluginMenuItems();
```

Menu detail: same-named menu items are **replaced**; every hot-reload rebuilds the menus you added in `Initialize`, so **do not cache menu objects yourself**.

### Context-menu icons

`AddClientContextMenuItem` accepts an `Icon` parameter on four of its six overloads, so a plugin can render its own icon next to a menu entry. Both the grouping (section) parent and the leaf command items display the icon.

```csharp
using System.Drawing;

// Section with an icon — the parent menu carries the icon
_context.AddClientContextMenuItem("My Plugin", "Scan", myIcon, clients => { /* ... */ });

// Leaf command under a path, with an icon
_context.AddClientContextMenuItemPath(@"My Plugin\Tools", "Ping", myIcon, clients => { /* ... */ });
```

Notes:

- The icon type is `System.Drawing.Icon`.
- The icon is automatically scaled to the console's DPI (`DpiImageScaling`), so supply a reasonably sized source icon (e.g. 16×16 or 32×32).
- Grouping (section) menus show the icon by default. Leaf command items also show the icon — the console keeps the dropdown image margin and switches the item to `ImageAndText` whenever an icon is supplied, so the picture is never suppressed.
- Without an icon, leaf items render as plain text, keeping the menu compact for text-only entries.


## 3. Client plugin (`IUniversalPlugin`)

```csharp
public interface IUniversalPlugin
{
    string   PluginId { get; }            // globally unique
    string   Version { get; }
    string[] SupportedCommands { get; }   // self-describing only; not validated

    void Initialize(object initData);                                // initData: byte[] | null
    PluginResult ExecuteCommand(string command, object parameters);   // parameters: byte[] | null
    void Cleanup();
    bool IsComplete { get; }              // true -> unloaded after this execution
}

public class PluginResult
{
    public bool   Success;
    public string Message;
    public object Data;         // MUST be byte[]
    public bool   ShouldUnload; // true -> unloaded after execution
    public string NextCommand;
}
```

### Hard rules (violating any of these breaks things)

| # | Constraint | Why |
|---|---|---|
| 1 | Target framework **net48** | the client agent is net48 |
| 2 | `PluginResult.Data` **must be `byte[]`** | the client does `(byte[])dataProperty.GetValue(result)` |
| 3 | `ExecuteCommand` `parameters` is `byte[]` or `null` at runtime | the framework passes the message's `Parameters` |
| 4 | **public parameterless constructor** | `Activator.CreateInstance(type)` |
| 5 | `TypeName` must be the **fully qualified type name** (namespace + class) | `asm.GetType(typeName, throwOnError: true)` |
| 6 | `PluginId` globally unique | the client stores by ID in a `ConcurrentDictionary` |
| 7 | `Initialize` must return quickly | runs on the client message thread; blocking stalls the heartbeat |

### Project file

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net48</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Platforms>AnyCPU</Platforms>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <OutputPath>bin\</OutputPath>
    <!-- Must end in .Client -> produces MyPlugin.Client.dll -->
    <AssemblyName>MyPlugin.Client</AssemblyName>
    <RootNamespace>MyPlugin.ClientModule</RootNamespace>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="Orion.Common">
      <HintPath>libs\net48\Orion.Common.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
</Project>
```

### Minimal implementation

```csharp
using System;
using System.Text;
using Orion.Common.Plugins;

namespace MyPlugin.ClientModule
{
    // Server uses TypeName = "MyPlugin.ClientModule.TaskPlugin"
    public sealed class TaskPlugin : IUniversalPlugin
    {
        public string   PluginId => "MyPlugin_Task";
        public string   Version  => "1.0.0";
        public string[] SupportedCommands => new[] { "run" };
        public bool IsComplete => false;

        public void Initialize(object initData) { }

        public PluginResult ExecuteCommand(string command, object parameters)
        {
            try
            {
                var args = parameters as byte[];
                var text = args != null && args.Length > 0 ? Encoding.UTF8.GetString(args) : "";
                return command == "run"
                    ? Ok("done: " + text)
                    : Fail("unsupported command: " + command);
            }
            catch (Exception ex)
            {
                return Fail(ex.Message);   // throwing unloads the plugin; always guard
            }
        }

        public void Cleanup() { }

        private static PluginResult Ok(string s) => new PluginResult
        {
            Success = true, Message = "OK",
            Data = Encoding.UTF8.GetBytes(s ?? ""),   // byte[]
            ShouldUnload = false, NextCommand = null
        };

        private static PluginResult Fail(string m) => new PluginResult
        {
            Success = false, Message = m,
            Data = Encoding.UTF8.GetBytes(""),        // byte[]
            ShouldUnload = false, NextCommand = null
        };
    }
}
```

### net48 dependency constraints (the most common trap)

Your net48 DLL is loaded by **two** processes: the client (real execution) and the server (catalog reads only `PluginId`/`Version`). When the net9 server loads a net48 assembly, any type that references an assembly missing from net9 throws `ReflectionTypeLoadException`, and the plugin won't even register.

- ✅ Reference only `Orion.Common.dll` + mscorlib / System / System.Core
- ✅ Return `PluginId` / `Version` / `SupportedCommands` as constant strings
- ✅ Use P/Invoke for Win32 APIs; for WMI, launch `cmd /c wmic ...` and read output
- ❌ Do **not** reference `System.Windows.Forms` / `System.Management` / NAudio / SharpDX

## 4. Two-half plugins: server drives client

Combine a `ServerPlugin` (or `UiExtensionPlugin`) half with a `ClientPlugin` half and fill both `server[]` and `client[]` in `plugin.json`. To send a command from the server to the client, pick one of three methods.

### Method A — the `client` array in `plugin.json` (recommended)

`ClientPluginCatalog` recursively scans `*.Client.dll` under `Plugins\` and auto-distributes them to online clients on connect (deduplicated by `PluginId:Version`). The server just sends the command:

```csharp
PushSender.ExecuteUniversalCommand(client, "MyPlugin_Task", "run", Encoding.UTF8.GetBytes("hi"));
```

### Method B — `AutoLoadToClients`

```csharp
public bool AutoLoadToClients => true;
```

The server embeds the client module as a resource and pushes it on client connect:

```xml
<EmbeddedResource Include="..\MyPlugin.Client\bin\MyPlugin.Client.dll"
                  LogicalName="MyPlugin.MyPlugin.ClientModule.dll" />
```

> Method B's generated `PluginId` is `{ClassName}_{randomGUID}` and **cannot be addressed precisely**. Use it only for one-shot "load and run" tasks. For later interaction, use Method A.

### Manual distribution + response

```csharp
UniversalPluginResponseHandler.RegisterType("MyPlugin", OnResponse);   // persistent callback
// type = substring before the first '_' in PluginId: "MyPlugin_Task" -> "MyPlugin"

PushSender.LoadUniversalPlugin(client, "MyPlugin_Task", clientDllBytes,
                               initData: null, typeName: "MyPlugin.ClientModule.TaskPlugin",
                               methodName: "Initialize");            // idempotent
PushSender.ExecuteUniversalCommand(client, "MyPlugin_Task", "run", null);

private void OnResponse(PluginResponse r)
{
    if (r.Command == "load") { /* load result */ return; }
    if (!r.Success) { /* failure */ return; }
    var text = r.GetText();   // = Encoding.UTF8.GetString(Data)
}
```

### ⚠️ Reading the client DLL bytes: don't use `Assembly.Location`

Plugins are **byte-loaded** (`Assembly.Load(File.ReadAllBytes(path))`), so `Assembly.Location` is empty. Any `Path.GetDirectoryName(GetExecutingAssembly().Location)` approach fails.

```csharp
private static byte[] LoadClientModule(string dllName)
{
    var candidates = new List<string>();
    var baseDir = AppDomain.CurrentDomain.BaseDirectory;
    if (!string.IsNullOrEmpty(baseDir))
    {
        var pluginsRoot = Path.Combine(baseDir, "Plugins");
        if (Directory.Exists(pluginsRoot))
            foreach (var f in Directory.GetFiles(pluginsRoot, dllName, SearchOption.AllDirectories))
                candidates.Add(f);
        candidates.Add(Path.Combine(baseDir, dllName));
    }
    foreach (var p in candidates)
        try { if (File.Exists(p)) return File.ReadAllBytes(p); } catch { }
    throw new FileNotFoundException($"Cannot find {dllName} (should be under Plugins)", dllName);
}
```

> If you declared `client` in `plugin.json`, you don't need to read bytes yourself — the catalog distributes automatically; just call `ExecuteUniversalCommand`.

### Always `Dispose` to unregister

`UniversalPluginResponseHandler`'s callback table is **static** and is not cleared by hot-reload, so stale callbacks fire repeatedly.

```csharp
public void Dispose()
{
    UniversalPluginResponseHandler.UnregisterType("MyPlugin", OnResponse);
}
```

`PluginManager.ReloadPlugins` calls `Dispose()` on every `IDisposable` plugin.

## 5. UI extensions (optional)

Implement `IUIExtensionPlugin` (which inherits `IServerPlugin`) to inject UI into the console:

```csharp
TabPage[]           CreateCustomTabs();      // add tabs
ToolStripItem[]     CreateToolbarItems();    // add toolbar buttons
ToolStripMenuItem[] CreateMenuItems();       // add under the Tools menu
void CustomizeForm(Form form);
void CustomizeControl(Control control);      // ⚠️ called recursively for EVERY control on the main form — keep it trivial
Form CreateCustomMainForm();
bool ShouldReplaceMainForm { get; }          // keep false
int  UIPriority { get; }                     // ascending; smaller = earlier
```

Rule: **all return values must be non-null**; return `Array.Empty<T>()` when not used.

Forms you create yourself must be themed manually:

```csharp
using Orion.Server.Forms.DarkMode;
DarkModeManager.ApplyDarkMode(form);
```

`TabPage` / `ToolStripItem` injected into the main form are **not** auto-themed — set colors by hand (background `Color.FromArgb(45,45,48)`, control back `Color.FromArgb(37,37,40)`, foreground `White`).

## 6. Directory, loading, and hot reload

### Layout

```
<Orion.exe dir>\
└── Plugins\
    └── MyPlugin\              <- one subfolder per plugin
        ├── plugin.json        <- required; missing it skips the whole folder
        ├── MyPlugin.dll
        ├── MyPlugin.Client.dll
        └── Newtonsoft.Json.dll
```

### Loading

- Server: scan each subfolder for `plugin.json` → `Assembly.Load(bytes)` → find the `IServerPlugin` type → `Initialize`. Files ending in `.Client.dll` are skipped on the server.
- Client catalog: recursively scan `*.Client.dll` (max depth 8); on discovery it raises `PluginsChanged` and auto-distributes to online clients.
- Plugins are loaded **by bytes**, so DLLs are not locked and can be overwritten while Orion runs.
- Third-party dependencies live in the plugin's own folder (`AssemblyResolve` walks plugin subfolders); name dependencies with a prefix to avoid collisions between plugins.

### Hot reload

A `FileSystemWatcher` (including subfolders) detects changes → **~1.5 s debounce** → `ReloadPlugins()`: dispose old plugins → clear UI extensions → clear menus → reload.

**Debug tip**: copy the compiled DLL into `Plugins\<your plugin>\` and it reloads within ~1 second — no restart needed.

> Old assemblies are **not** unloaded from the AppDomain (.NET does not support it); frequent reloads grow memory. This is expected.

### Resource files (.sys / .ico / etc.)

Binary resources ship alongside the plugin and are located at `Plugins\<subfolder>\<file>`:

```csharp
string baseDir = AppDomain.CurrentDomain.BaseDirectory;
string direct  = Path.Combine(baseDir, "Plugins", "MyPlugin", "extra.sys");
// fallback: Directory.GetFiles(pluginsRoot, fileName, SearchOption.AllDirectories)
```

Copy resources into the output in the csproj:

```xml
<Target Name="CopyExtraFiles" AfterTargets="Build">
  <Copy SourceFiles="assets\extra.sys" DestinationFolder="$(OutDir)" />
</Target>
```

## 7. Packaging as `.Orion`

A `.Orion` file is just a ZIP with a renamed extension. It must contain `plugin.json` and **may contain subfolders** (dependencies, architecture folders), which are preserved.

**7-Zip (recommended)**
```bat
pushd "C:\dev\MyPlugin\publish"
" C:\Program Files\7-Zip\7z.exe" a -tzip -mx=9 "..\MyPlugin.Orion" * -r
popd
```

**PowerShell**
```powershell
Compress-Archive -Path "C:\dev\MyPlugin\publish\*" -DestinationPath "MyPlugin.Orion" -Force
```

> `cd` into the directory and compress its **contents** — do not compress the folder from outside (that adds an extra nesting level). The importer has **Zip Slip** protection: entries with `../` or absolute paths are rejected.

**Install**: Plugin Manager → Import (multi-select supported), or **drag the `.Orion` directly onto the plugin list**.

## 8. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Plugin not visible in manager | `plugin.json` missing, or `server`/`client` both empty | check filename and field spelling |
| Visible but inert | class not `public` / no public parameterless ctor / doesn't implement `IServerPlugin` | check visibility and ctor |
| Log "Plugin init failed" | `Initialize` threw | use `BeginInvoke` for UI work |
| Client plugin `ReflectionTypeLoadException` | net48 DLL references a net9-missing assembly | see §3 dependency constraints |
| "Duplicate client plugin id" | two `.Client.dll` share a `PluginId` | make it unique |
| Loads but commands get no response | `TypeName` not fully qualified, or `PluginId` mismatch | check namespace+class and ID spelling |
| Command returns `InvalidCastException` | `PluginResult.Data` not `byte[]` | see §3 hard rules |
| Changed code but not redistributed | cache key is `PluginId:Version` | bump `version` |
| Client DLL not found | used `Assembly.Location` to locate | see §4 |

## 9. API quick reference

```csharp
// PushSender (Orion.Server.Networking)
static void LoadUniversalPlugin(Client c, string pluginId, byte[] bytes,
                                byte[] initData, string typeName, string methodName);
static void ExecuteUniversalCommand(Client c, string pluginId, string command, byte[] parameters);

// UniversalPluginResponseHandler (Orion.Server.Messages)
static void Register(string pluginId, Action<PluginResponse> cb);        // one-shot
static void RegisterType(string pluginType, Action<PluginResponse> cb);  // persistent
static void Unregister / UnregisterType(...);
static event Action<PluginResponse> ResponseReceived;                    // global

// PluginResponse
Client Client; string PluginId; string Command; bool Success;
string Message; byte[] Data; bool ShouldUnload; string NextCommand;
string GetText();   // Encoding.UTF8.GetString(Data)
```

## 10. Known limitations

1. **Assemblies cannot be unloaded** — .NET can't unload a single Assembly; hot reload only drops references and reloads bytes, so memory grows.
2. **`AutoLoadToClients` PluginId carries a random GUID** — not precisely addressable; one-shot tasks only.
3. **The callback table is static** — you must `IDisposable`-unregister yourself or callbacks repeat.
4. **`CustomizeControl` is recursive** — it runs for every control on the main form; keep the logic trivial.

## Pre-publish checklist

- [ ] `plugin.json` at the plugin folder root, fields spelled correctly
- [ ] `server` DLL is **net9.0-windows**; `client` DLL is **net48** and ends in **`.Client.dll`**
- [ ] Both classes are `public`, non-abstract, with a public parameterless constructor
- [ ] Client `PluginId` globally unique; `TypeName` is the fully qualified type name
- [ ] `PluginResult.Data` is always `byte[]`
- [ ] Client does **not** reference `System.Windows.Forms` / `System.Management`
- [ ] You reference `libs\Orion.dll` (not `Orion.Server.dll`)
- [ ] Plugin-folder file access uses `BaseDirectory\Plugins`, **not** `Assembly.Location`
- [ ] `RegisterType` type name = substring before the first `_` in `PluginId`
- [ ] Plugins that registered callbacks implement `IDisposable` and unregister in `Dispose`
- [ ] `version` bumped after functional changes
