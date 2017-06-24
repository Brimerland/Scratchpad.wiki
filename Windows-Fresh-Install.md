After installing Windows...

- Adjust privacy settings
- Adjust Power and Sleep settings
- Make the explorer show known file extensions
- Disable indexing on all volumes
- Disable hibernation by using 'powercfg -h off' in administrative shell
- Disable Autostart of OneDrive
- remove bloatware for all future users using powershell:

    DISM /Online /Get-ProvisionedAppxPackages | Select-String -Pattern 'PackageName : (.*)' | foreach{ $_.Matches } | foreach { $_.Groups[1].Value } | foreach { DISM /Online /Remove-ProvisionedAppxPackage /PackageName:$_ }

- remove bloatware already installed for the current user using powershell (errors will appear for some packages which can not be uninstalled):

    Get-AppxPackage | foreach { Remove-AppxPackage $_ }

- Unpin unused stuff from task bar
- Unpin usused stuff from start menu    

And then ... install more:
- Firefox
- Notepad++
- 7zip
- VLC Media Player
