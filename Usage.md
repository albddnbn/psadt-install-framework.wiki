To create your customized PSADT deployment/installation script, download the PSADT-Install-Framework, unzip, and execute the configuration script (replace.ps1).

```powershell
Powershell.exe -ExecutionPolicy Bypass ./replace.ps1
```

# Replace.ps1 config script

The PSADT-Install-Framework revolves around the configuration script: ```replace.ps1```.

**Replace.ps1 configures several important items in the AppName folder:**  

<table>
<tr>
<td><b>'Variable' name</b></td>
<td><b>Description</b></td>
<td><b>Use</b></td>
</tr>

<tr>
<td>Application Name
</td>
<td>Desired name for application.
</td>
<td><ul>
<li>AppName folder</li>
<li>Deploy-AppName.ps1</li>
<li>Application Name folder for app files created in AppName/Files directory.</li>
</ul>
</td>
</tr>

<tr>
<td>Application Executable/Process
</td>
<td><p>Deploy-AppName.ps1 will attempt to close down any running processes with this name, before running the 'installation'.</p>
<p>Shortcuts will target executable with this name</p>
</td>
<td>
<ul>
<li>Shortcut targets</li>
<li>Force-closing process(es)</li>
</ul>
</td>
</tr>

<tr>
<td>Other Conflicting Processes
</td>
<td>
Used with Application Executable to create a <b>comma-separated list</b> of processes that are force-closed before the installation phase of the deployment script.
</td>
<td>
<ul>
<li>Force-closing process(es)</li>
</ul>
</td>
</tr>

<tr>
<td>Source Folder Destination
</td>
<td>
<p>System-wide location for application folder/files on each target system.</p>
<p>Even <b>'user' installations</b> require a source folder destination --> new users logging into the system trigger a scheduled task that copies application files from the system-wide location to their home directory</p>
</td>
<td>
</td>
</tr>

<tr>
<td>Dependencies
</td>
<td>The framework allows for installation of application dependencies using the filename and silent install switches.
</td>
<td>
</td>
</tr>

<tr>
<td> > Search Registry
</td>
<td>
Allows user to search registry if dependency is installed and they'd like to find it's official Display Name.
</td>
<td>
</td>
</tr>

<tr>
<td> > Dependency filename
</td>
<td>
Corresponds to dependency .exe or .msi installer file.
</td>
<td>
</td>
</tr>

<tr>
<td> > Dependency Application name
</td>
<td>
Used to check whether dependency is already installed on system.
</td>
<td>
</td>
</tr>

<tr>
<td> > Dependency Silent switches
</td>
<td>
Used for silent installation of dependency.
</td>
<td>
</td>
</tr>
</table>