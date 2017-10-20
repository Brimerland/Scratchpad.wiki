After installing Windows...

- Adjust privacy settings
- Adjust Power and Sleep settings
- Make the explorer show known file extensions
- Disable indexing on all volumes
- Disable hibernation by using 'powercfg -h off' in administrative shell
- Disable OneDrive
  Try to uninstall. If that doesn't work do the following.

  On Win Pro
  Use gpedit
  Computer Configuration -> Administrative Templates -> Windows Components
  -> OneDrive -> Prevent the usage on OneDrive for file storage

  If the OneDrive icon in explorer still remains use regedit and set 
    HKEY_CLASSES_ROOT\CLSID\{018D5C66-4533-4307-9B53-224DE2ED1FE6}\System.IsPinnedToNameSpaceTree
  to 0.

- remove bloatware for all future users using powershell:
    (Excluding Calc, MSPaint and Store) 

        DISM /Online /Get-ProvisionedAppxPackages | Select-String -Pattern 'PackageName : (.*)' | foreach{ $_.Matches } | foreach { echo $_.Groups[1].Value } | where { -not (($_ -match "store") -or ($_ -match "calc") -or ($_ -match "mspaint"))  }  | foreach { DISM /Online /Remove-ProvisionedAppxPackage /PackageName:$_ }


- remove bloatware already installed for the current user using powershell (errors will appear for some packages which can not be uninstalled):
    (Excluding Calc, MSPaint and Store)

        Get-AppxPackage | where { -not (($_.Name -match "store") -or ($_.Name -match "calc") -or ($_.Name -match "mspaint"))  } | foreach { Remove-AppxPackage $_ }
    You might do this again after some time since Windows might be still installing stuff.

- Unpin unused stuff from task bar
- Unpin usused stuff from start menu    

And then ... install more:
- Firefox
- Notepad++
- 7zip
- VLC Media Player
