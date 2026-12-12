<p align="center">
<img src="./assets/Sonnenberg.png" alt="Sonnenberg Logo" width="128" height="128">
</p>
<h2 align="center">Sonnenberg</h2>
<p align="center">
A Tiny But Useful Windows Explorer Extension For Developers
  <br>
  <br>
<a href="#get-setup-file"><strong>Get Setup File</strong></a>
  <br>
  <br>
<a href="https://github.com/demispatti/Sonnenberg/issues/new?template=bug.md" target="_blank">Report A Bug</a><br>
  <a href="https://github.com/demispatti/Sonnenberg/issues/new?template=feature.md&labels=feature" target="_blank">Request Feature</a>
</p>


---
## Table Of Contents
- [Features](#features)
- [Get Setup File](#get-setup-file)
- [Getting Started](#getting-started)
- [Automatic Project Setup (recommended)](#automatic-project-setup-recommended)
- [Manual Project Setup](#manual-project-setup)
- [Running The Tests](#running-the-tests)
- [Modernization](#modernization)
- [Debugging The ShellServer](#debugging-the-shell-server)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Frequently Asked Questions](#documentation)
- [Bugs And Feature Requests](#bugs-and-feature-requests)
- [Contributing](#contributing)
- [Versioning](#versioning)
- [Creator](#creator)
- [Copyright And License](#copyright-and-license)
- [Built With](#built-with)
- [Acknowledgments](#acknowledgments)

---
## Features
This application extends the Windows Explorer context menu. After installation, you'll find the Sonnenberg icon with a drop down inside the Windows Explorer context menu.
Depending on the context, you'll be able to:

- Copy the path(s) of the clicked item(s), folder(s) or directory/directories, also in Unix-style
- Open PowerShell inside any directory and folder
- Open Command Prompt inside any directory and folder
- Count lines of text and code files, with or without blank lines, and copy the result to the clipboard

### What It Looks Like
![Context Menu](./assets/image.jpg)
Works with any theme.

---
## Get Setup File
- **Windows 11 native preview (x64 and ARM64):** Download the ZIP from [Sonnenberg Explorer 1.1.4.60](https://github.com/demispatti/Sonnenberg/releases/tag/1.1.4.60) and follow the [Windows 11 test checklist](docs/WINDOWS-11-MANUAL-TESTS.md). The MSIX packages use test certificates. Install only on an authorized test PC or disposable VM.
- **Legacy SharpShell (x86 and x64):** Choose the language and architecture from the [legacy MSI installers](./dist). On Windows 11, this build appears under **Show more options**.

---
## Getting Started
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites
Software:
- [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/)
- [WiX Toolset 3.14.1](https://www.nuget.org/packages/WiX/3.14.1) (restored through NuGet)

Visual Studio Extensions:
- [Microsoft Visual Studio Installer Projects](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects)
- WiX Toolset Visual Studio Extension from [here](https://wixtoolset.org/releases/)
- [Wax](https://marketplace.visualstudio.com/items?itemName=TomEnglert.Wax)

Project:
- [Clone](https://github.com/demispatti/Sonnenberg.git) the repository.

---
## Automatic Project Setup (recommended)
This method depends on *Visual Studio Command Prompt*, which is shipped with recent versions of Visual Studio. It will be located automatically.

### 1. Run Setup Solution (Setup.ps1)
Do **not open** any project files or the solution in an editor or an IDE while running the setup script, or you will get error messages and you will have to repeat the setup process.
In the solution folder on your file system, right-click on *setupSolution.ps1* script from within a Windows Explorer Window and select *Run with PowerShell*. Enter your name and your company name. 
This script will take care of all the necessary steps and actions it takes to get your own clone up and running, and ensure that you can run the tests and build MSI packages (for more information, see "Manual Project Setup").
After the setup script has finished, open the solution with the IDE of your choice, restore the packages and build the solution. 
**To create the installer file, just build the installer project for the platform of your choice**.
**To reset the solution, simply run Reset.ps1**

---
## Manual Project Setup
If the Quick Start option should fail, you have to setup the solution manually. Just follow these simple steps in order to get up and running:

### 1. Create Assembly Info GUIDs
Create a GUID for each project's AssemblyInfo.cs file where it says YOUR_GUID_HERE.

### 2. Create Product.wxs File GUIDs
Inside the *Installer Project*, open Product.wxs and create *unique UPPERCASE* GUIDs in it where it says YOUR_GUID_HERE.

### 4. Product.wxs: Enter Manufacturer Name
Replace YOUR_MANUFACTURER_NAME_HERE with your name (required).

### 5. Build The Solution
Restore the packages and build the solution. To create the installer file, just build the installer project for the platform of your choice.

---
## Running The Tests
Portable behavior can be developed and tested on macOS, Linux, Windows x64, and Windows ARM64:

```shell
dotnet run --project tests/Sonnenberg.Core.Tests/Sonnenberg.Core.Tests.csproj --configuration Release
```

The legacy .NET Framework projects still require Windows and Visual Studio Build Tools.

---
## Modernization

The native `IExplorerCommand` host targets the primary Windows 11 context menu and has test-signed MSIX packages for x64 and ARM64. CI builds and smoke-tests both architectures; use the [manual checklist](docs/WINDOWS-11-MANUAL-TESTS.md) to verify the integration in Explorer. The transitional SharpShell build remains available under **Show more options**.

---
## Debugging The Shell Server

### Prerequisites
Note #1:  
*if* you already take advantage of **Sonnenberg** on your computer, you need to stop the service first (e.g. via the Start Menu), in order to debug the ShellServer.dll you built.

Note #2:  
In order to debug the ShellServer.dll, you need a copy of the [SharpShell ServerManager](https://github.com/dwmkerr/sharpshell/releases/download/v2.7.2.0/ServerManager.zip). Download and unzip it.

### Start Debugging
1. Execute **ServerManager.exe** as Administrator. Select *File->Load Server*, navigate to "Sonnenberg\ShellServer\bin\Debug", and select *ShellServer.dll*.
2. Click *Server*, and then first *install* the Server and then *register* it for the architecture you want to debug.
3. Click *Explorer*. Make sure there is a tick where it says *Always Unload DLLs*.
4. Click *Restart Explorer*.
5. Open a Windows Explorer window up again.
6. In your IDE, click on the *Debug* tab and attach to process (explorer.exe).
7. Debug.
8. In order to rebuild, you need to go trough the *Stop Debugging* process described below.

Note #3 (of 3):
In order to rebuild anything, you need to make sure the Shell Server ,A.K.A. ShellServer.dll, isn't installed and/or registered, since the file is locked by Windows Explorer during debugging as it is attached to an explorer.exe process. So you must have *Stopped Debugging* properly.
In addition, the Server Manager Window needs to be closed.

### Stop Debugging
1. In ServerManager.exe, mark ShellServer.dll.
2. Click *Server*, and then first *unregister* the Server and then *uninstall* it for the architecture you were debugging.
3. Click *Explorer*. Make sure there is a tick where it says *Always Unload DLLs*.
4. Click *Restart Explorer*.
5. *Close* ServerManager.exe.
6. Do your build-thing.
7. in order to debug again, well, you know...

---
## Deployment
For the Windows 11 preview, see [Get Setup File](#get-setup-file). To deploy a legacy build from source, build the installer project for the desired platform and deploy the MSI file.

---
## Documentation

- [Windows 11 modernization strategy](docs/MODERNIZATION.md)
- [Manual Windows 11 integration tests](docs/WINDOWS-11-MANUAL-TESTS.md)

---
## Frequently Asked Questions
#### Where do I interact with this extension and how does it work?
After installation, you'll find the Sonnenberg icon with a drop down inside the Windows Explorer context menu. Depending on the context, you'll be able to:

- Copy the path of the clicked item, folder or directory, also in Unix-style
- Open PowerShell inside any directory and folder
- Open Command Prompt inside any directory and folder
- Count lines of text and code files, with or without blank lines, and copy the result to the clipboard


#### Are there any known limitations?
The native Windows 11 preview is test-signed, not production-signed. In the primary menu, use Windows' **Copy as path** for selected items; Sonnenberg's forward-slash variant remains available. Sonnenberg's own **Copy Path** is available on the folder background. The legacy WiX installer source still requires project-specific GUID and manufacturer values before it is release-ready.

#### Are there any known issues?
No.

---
## Bugs And Feature Requests
Have a bug or a feature request? Please first read the [issue guidelines](https://github.com/demispatti/Sonnenberg/blob/master/.github/CONTRIBUTING.md#using-the-issue-tracker) and search for existing and closed issues. If your problem or idea is not addressed yet, [please open a new issue](https://github.com/demispatti/Sonnenberg/issues/new).

---
## Contributing
Please read through our [contributing guidelines](https://github.com/demispatti/Sonnenberg/blob/master/.github/CONTRIBUTING.md). Included are directions for opening issues, coding standards, and notes on development.

Moreover, if your pull request contains JavaScript patches or features, you must include [relevant unit tests](https://github.com/demispatti/Sonnenberg/tree/master/js/tests). All HTML and CSS should conform to the [Code Guide](https://github.com/demispatti/code-guide), maintained by [Demis Patti](https://github.com/demispatti).

Editor preferences are available in the [editor config](https://github.com/demispatti/Sonnenberg/blob/master/.editorconfig) for easy use in common text editors. Read more and download plugins at <https://editorconfig.org/>.

---
## Versioning
For transparency into our release cycle and in striving to maintain backward compatibility, Sonnenberg is maintained under [the Semantic Versioning guidelines](https://semver.org/). Sometimes we screw up, but we adhere to those rules whenever possible.

See [the Releases section of our GitHub project](https://github.com/demispatti/Sonnenberg/releases) for changelogs for each release version of Nicescroll.

---
## Creator
**Demis Patti**
<https://github.com/demispatti>

---
## Copyright And License
This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

---
## Built With
* [SharpShell](https://github.com/dwmkerr/sharpshell)
* [nUnit](https://nunit.org/)
* [WiX Toolset](https://wixtoolset.org/)

---
## Acknowledgments
* Microsoft - Thanks for [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/?rr=https%3A%2F%2Fwww.google.com%2F)
* [Dave Kerr](https://github.com/dwmkerr) - Thanks for SharpShell

