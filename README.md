# MyFullServiceStateImplementation

A simple Windows Service written in C# (.NET) that demonstrates all the service lifecycle states and logs each transition to a text file.

## Features

- Handles all service events: **Start, Pause, Continue, Stop, Shutdown**
- Logs every state change with a timestamp to `ServiceStateLog.txt`
- Log directory is configurable through `App.config`
- Includes a `ProjectInstaller` for easy installation with `installutil`

## Requirements

- Windows
- .NET Framework 4.x
- Visual Studio (to build)
- Administrator privileges (to install and run the service)

## Configuration

Edit `App.config` to set the log directory:

```xml
<appSettings>
  <add key="LogDirectory" value="E:\ServiceLogs" />
</appSettings>
```

The folder is created automatically if it does not exist.

> **Note:** After building, make sure `MyFullServiceStateImplementation.exe.config` is in the same folder as the `.exe`.

## Build

1. Open the solution in Visual Studio.
2. Build in **Debug** or **Release** mode.
3. Copy the `.exe` and `.exe.config` files to your install folder (for example `E:\MyServices`).

## Install

Open **Command Prompt as Administrator**:

```
cd C:\Windows\Microsoft.NET\Framework64\v4.0.30319
installutil.exe "E:\MyServices\MyFullServiceStateImplementation.exe
