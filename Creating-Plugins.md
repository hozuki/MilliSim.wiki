MilliSim is designed to support *extensions*, or, in a more common word, *plugins*. The program itself provides some core features, and all the rest is up to plugins.

MilliSim supports these kinds of plugins:

| Kind | Wiki Page | Information |
|--|--|--|
| Score format |  [Creating Score Format Plugins](Creating-Score-Format-Plugins) | This kind of plugin provides the ability to read and/or write different score formats. |
| Audio format | [Creating Audio Format Plugins](Creating-Audio-Format-Plugins) | This kind of plugin enables MilliSim to play various audio file formats as background music or sound effects. |
| Note animation | [Creating Note Animation Plugins](Creating-Note-Animation-Plugins) | This kind of plugin lets you control note movements during playing, simulating different games. |

# General Programming

Extensibility of MilliSim is provided by [Managed Extensibility Framework](https://docs.microsoft.com/en-us/dotnet/framework/mef/) (MEF). More accurately, MEF 2 (`System.Composition`). For its basic usage, please read [this ASP.NET Blog post](https://weblogs.asp.net/ricardoperes/using-mef-in-net-core) and [this tutorial](https://www.tutorialspoint.com/dotnet_core/dotnet_core_managed_extensibility_framework.htm).

To develop a plugin project, you should add the [System.Composition NuGet package](https://www.nuget.org/packages/System.Composition/) and reference the assemblies. To declare a class as a plugin, you should mark the class with an `ExportAttribute`. Please refer to the wiki pages in each kind of plugins for more details.

Please remember that *every* plugin class will be instantiated by its *public, parameterless constructor*. Each class will be instantiated only once.

The compiled plugin assemblies should be placed at:

- `$WORK_DIR`, or
- `$WORK_DIR/plugins`,

where `$WORK_DIR` is MilliSim's working directory. They will be automatically discovered by MEF. Exact case naming ("plugins", not "Plugins") is suggested.
