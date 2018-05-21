Copied from here: https://gist.github.com/roy-t/2f089414078bf7218350e8c847951255

This guide will provide you with a workaround for using XNA in Visual Studio 2017. This will solve problems with the target files and Microsoft.Build.Framework.dll such as:
`Error loading pipeline assembly "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0\Microsoft.Build.Framework.dll"`

1. Download a modified version of the XNA vsix: https://github.com/CompletelyFairGames/dwarfcorp/blob/master/MXA/XNA%20Game%20Studio%204.0.6%20(2017).zip
2. Unzip XNA Game Studio 4.0.vsix and replace the `<Installation />` tag in extension.vsixmanifest with this:

```
 <Installation InstalledByMsi="false">
    <InstallationTarget Version="[12.0,16.0)" Id="Microsoft.VisualStudio.VSWinDesktopExpress" />
    <InstallationTarget Version="[12.0,16.0)" Id="Microsoft.VisualStudio.Pro" />
    <InstallationTarget Version="[12.0,16.0)" Id="Microsoft.VisualStudio.Premium" />
    <InstallationTarget Version="[12.0,16.0)" Id="Microsoft.VisualStudio.Ultimate" />
    <InstallationTarget Version="[14.0,16.0)" Id="Microsoft.VisualStudio.Community" />
    <InstallationTarget Version="[14.0,16.0)" Id="Microsoft.VisualStudio.Enterprise" />
  </Installation>
  ```
 3. Place everything in a zip file again and change the extension to vsix (if not already). 

 4. Open the ReadMe in the zip file and follow instructions by installing the programs in their numbered order. (The vsix file should give a warning message but other than that install for VS2017 without problems.)
  
 4. Copy everything from `C:\Program Files (x86)\MSBuild\Microsoft\XNA Game Studio` to `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\Microsoft\XNA Game Studio` (You'll have to make a new folder called XNA Game Studio)
 
 5. Open the Visual Studio 2017 developer command prompt by searching for `Developer command prompt for VS 2017` **as administrator** and execute
 the following code: (this will add the new version of Microsoft.Build.Framework to the Global Assembly Cache).

``` 
cd C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin
gacutil /i Microsoft.Build.Framework.dll
```

Note that the bug is tracked here: https://github.com/Microsoft/msbuild/issues/1831

After this you should be able to work with XNA in Visual Studio 2017 without problems. Remember that you can upgrade the .Net version XNA uses 
by manually editing the csproj files in notepad :).

- Roy Triesscheijn
@roytries
http://roy-t.nl
