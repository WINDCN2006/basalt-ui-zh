# Basalt UI

A Windows tray app around [basalt](https://github.com/jesdga95/basalt): run the inference server from the tray instead of a terminal.

![The dashboard showing a running config, machine memory and GPU figures, and the console](docs/screenshot.png)

- **Named configs** let you load and stop full basalt documents with a click. Several can run at once on their own ports.
- **Hardware status** shows RAM and VRAM, GPU utilisation, temperature and power, throughput charts, and per-model request history.
- **Load preview** estimates VRAM, RAM, and disk use before a model loads.
- **Model downloads** search Hugging Face and download `.basalt` or `.gguf` packs with resumable, checksummed transfers.
- **Console** shows basalt output in a selectable, filterable log pane that can be saved.

The desktop interface in this repository has a Simplified Chinese translation. The engine's web interface and configuration field names remain in English.

## Build

Requires the .NET 10 SDK and Windows desktop components.

```powershell
dotnet build src/BasaltUI/BasaltUI.csproj -c Release
dotnet publish src/BasaltUI/BasaltUI.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

## Upstream

Based on [hvmzx/Basalt-UI](https://github.com/hvmzx/Basalt-UI). This repository does not add a license file. Refer to the upstream repository for its licensing terms.
