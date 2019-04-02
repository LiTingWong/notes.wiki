Required dialogs to build custom UI:
https://docs.microsoft.com/en-us/windows/desktop/Msi/ice20

Standard Actions: https://docs.microsoft.com/en-us/windows/desktop/Msi/standard-actions-reference


adding a scheduled task using msi:
```xml
<CustomAction Id="scheduledTask" 
      HideTarget="yes" Return="check" Directory="INSTALLDIR" Execute="deferred" Impersonate="yes"
      ExeCommand="&quot;[SystemFolder]SCHTASKS.EXE&quot; /CREATE /SC WEEKLY /MO 1 /F /RL HIGHEST /TN &quot;\taskFolder/Schedule Task Name&quot; /TR &quot;'[INSTALLDIR]scheduleTask.exe'&quot; /RU [USER] /RP [PASSWORD]"  />

    <CustomAction Id="RemoveScheduledTask"
      Directory="INSTALLDIR" Execute="immediate" Return="ignore" Impersonate="yes"
      ExeCommand="&quot;[SystemFolder]SCHTASKS.EXE&quot; /Delete /F /TN &quot;taskFolder/Schedule Task Name&quot;"  /> 
    
    <InstallExecuteSequence>
      <Custom Action="scheduledTask" After="InstallFiles">( &amp;feature=3)AND NOT (!feature= 3 )</Custom>
      <Custom Action="RemoveScheduledTask" Before="RemoveFiles">(&amp;feature=2) AND (!feature=3)</Custom>
    </InstallExecuteSequence>
```