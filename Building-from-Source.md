# Building from Source

## Prerequisites

- **.NET 9.0 SDK**
- **Visual Studio 2022** with the **.NET desktop development** workload (for the WinForms designer)
- Windows 7 SP1 or later (target environment for the client)

## Repository layout

```
Orion.sln
├── Orion/            Server (operator console)        — net9.0-windows
├── Orion.Client/     Client agent (built by Builder)  — net48
└── Orion.Common/    Shared messages and contracts    — multi-target
```

## Build steps

1. Open `Orion.sln` in Visual Studio 2022.
2. Build the solution in **Release** configuration. This produces:
   - `Orion.exe` — the server operator console
   - the `Orion.Client` project output, which the Builder consumes to produce the client
3. Run the server (`Orion.exe`). In the **Builder** tab, generate the client (`Orion.Client.exe`) and deploy it to the target host.
4. When the target runs the client, it appears in the server's client list and can be managed.

> **About `client.bin`**: the Builder reads the compiled `Orion.Client` output to embed connection settings. Make sure you have built `Orion.Client` at least once (Release) before using the Builder.

## Command line

You can also build without Visual Studio:

```bash
dotnet build Orion.sln -c Release
```

## Runtime notes

- The **server** runs on **.NET 9** (Desktop Runtime).
- The **client** targets **.NET Framework 4.8** and needs no SDK on the target machine — .NET Framework 4.8 is preinstalled on most Windows 10/11 systems.
- A prebuilt client and the .NET 9 Desktop Runtime installer are provided on the [Releases](https://github.com/SilverFox-201105/Orion-RAT/releases) page for convenience.
