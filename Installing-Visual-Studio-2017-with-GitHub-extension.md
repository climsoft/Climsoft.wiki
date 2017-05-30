**NOTE:** This guide also contains instructions for [installing the Visual Studio GitHub extension](#github-extension), you'll need to do this each time you install a new version of Visual Studio.

### Summary

The installer for Visual Studio 2017 requires us to perform an extra step during setup to install the components that we need, when you reach the screen below, **make sure you select `.NET desktop development`** (in the box in the top right).

---

![Installer screen asking which workloads to install](https://github.com/opencdms/climsoft.org/blob/master/wiki/vs_2017_installer_workloads.png?raw=true)

### Full guide

#### Downloading

Visit http://www.visualstudio.com/downloads and select `Visual Studio Community (Free download)`. Download and run the installer.

### .NET

If the installer prompts you to install the .NET Framework, then follow the links to install this first (the first link takes you to a page with the option to "Download .NET Framework 4.6 or higher".

![.NET 4.6 of higher required](https://github.com/opencdms/climsoft.org/blob/master/wiki/vs_2017_dotnet_required.png?raw=true)

The second link you need to follow is circled in red in the image below.

![Link to download for installing .NET](https://github.com/opencdms/climsoft.org/blob/master/wiki/vs_2017_dotnet_required2.png?raw=true)

#### Restart and sign in

The installer requires the computer to restart before the setup is complete. Once you've restarted, launch Visual Studio 2017 and sign in with your Microsoft account.

#### GitHub extension

Navigate to the `Tools` menu and select `Extensions and Updates...`.

The Extensions and Updates window initially shows the extensions that you *already* have installed.  Make sure you click `Online` to search for online extensions (shown in red below), you can then search for `github` using the search box at the top right (shown in green).

![Finding online extensions](https://github.com/opencdms/climsoft.org/blob/master/wiki/vs_2017_github_extension2.png?raw=true)

Click download. You will have to restart Visual Studio before the extension will be installed and made available.

#### Uninstalling old versions

Visual Studio 2017 will be installed alongside any old copies of Visual Studio - so it's easy to end up with VS2013, VS2015 and VS2017 all installed on your computer at the same time. To remove the old versions, go to `Control Panel` > `Programs` > `Uninstall a program`, double click the entry for Microsoft Visual Studio Community 2013 (or 2015) and select `Uninstall`