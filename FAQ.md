# FAQ

**Q: The client won't start and reports a missing .NET runtime.**
The client targets **.NET Framework 4.8**. On the target machine, .NET Framework 4.8 must be present. The prebuilt client and a .NET 9 Desktop Runtime installer are provided on the [Releases](https://github.com/SilverFox-201105/Orion-RAT/releases) page for convenience.

**Q: Do I need the .NET SDK on the target machine?**
No. The client runs on .NET Framework 4.8, which is preinstalled on most Windows 10/11 systems. The SDK is only required to build from source.

**Q: Is Orion open source?**
Yes. Orion is licensed under **GPL-3.0** and the source is in this repository.

**Q: Can I use Orion commercially?**
GPL-3.0 permits use, modification, and redistribution, including in commercial contexts, provided the GPL-3.0 terms are honored — any distributed derivative must also be GPL-3.0 with its source made available.

**Q: How do I add my own features?**
Via the plugin system — see [Plugin Development](Plugin-Development).

**Q: Where are plugins stored?**
In a `Plugins/` subfolder next to `Orion.exe`, one subfolder per plugin, each containing a `plugin.json` and the plugin assemblies.

**Q: The server and client can't connect.**
Verify the connection settings baked in by the Builder match the server's listening address and port, and that any firewall allows the traffic. Communication is TLS-encrypted and can be enforced.

**Q: Where can I get help or report issues?**
Open an issue on the [repository](https://github.com/SilverFox-201105/Orion-RAT/issues).
