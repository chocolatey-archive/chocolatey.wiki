# DEPRECATED FOR 0.9.9+ - use https://github.com/chocolatey/choco/wiki instead

#Install-ChocolateyDesktopLink
`Install-ChocolateyDesktopLink $targetFilePath`  
  
##Description
This adds a shortcut on the desktop to the specified file path.  
  
##Parameters
###$targetFilePath (important)
This is the location to the application/executable file that you want to add a shortcut to on the desktop.  
Example: `'C:\tools\NHibernateProfiler\nhprof.exe'`  
  
##Examples
`Install-ChocolateyDesktopLink 'C:\tools\NHibernateProfiler\nhprof.exe'`  
  
[[Helper Reference|HelpersReference]]  