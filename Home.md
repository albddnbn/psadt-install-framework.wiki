![https://github.com/albddnbn/psadt-install-framework/blob/38a832f9a767df1dca726a65c258cb68cfd7220b/img/psadt_install_logo.jpg](https://github.com/albddnbn/psadt-install-framework/blob/38a832f9a767df1dca726a65c258cb68cfd7220b/img/psadt_install_logo.jpg)

Welcome to the psadt-install-framework wiki!

# Introduction

This 'framework' should be used to 'install' an application on a Windows system. 'Install' is in quotes because this framework was constructed to create installation packages for applications that don't have traditional MSI or EXE installers.

After running the configuration script, the Deploy-AppName.ps1 installation script will be able to:
1. Copy application folder/files to system-wide or user-specific locations.
2. Create Start Menu and Desktop shortcuts pointing to application executable.
3. Compile an executable stored in ```C:\WINDOWS\SysWow64\AppName``` that removes applications folders/files/shortcuts from system.
4. Create entry in Windows Registry citing Application name (DisplayName), and UninstallString (pointing to uninstall executable) to make 'application' visible and able to be uninstalled through Windows Start > Apps & Features (Installed Apps).

# Walkthroughs

## VS Code

Creation of VS Code installation package: [https://medium.com/@abuddenb/source-file-installation-framework-using-the-powershell-app-deployment-toolkit-19af4fde4b58](https://medium.com/@abuddenb/source-file-installation-framework-using-the-powershell-app-deployment-toolkit-19af4fde4b58)  

## HandBrake

A slightly more involved example, which includes dependencies and shows a 'user' installation.

Creation of HandBrake installation package: [https://medium.com/@abuddenb/psadt-install-framework-with-dependency-walkthrough-handbrake-99b78734e007](https://medium.com/@abuddenb/psadt-install-framework-with-dependency-walkthrough-handbrake-99b78734e007)  