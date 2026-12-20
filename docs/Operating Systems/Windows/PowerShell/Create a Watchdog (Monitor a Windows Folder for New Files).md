# Create a Watchdog (Monitor a Windows Folder for New Files)

## Create Watchdog

One way to monitor for file events, specifically, is with a feature in Windows called event tracing. Event tracing allows administrators to subscribe to certain events happening in the background on a Windows computer and take some action on that event when it happens.

To monitor a folder for new files in Windows with PowerShell, we can use a .NET class called FileSystemWatcher.

```powershell
# This class is in the System.IO namespace and can be created with the New-Object cmdlet.
$watcher = New-Object System.IO.FileSystemWatcher

# Once you've instantiated the object, you can then provide various "parameters" to the watcher by assigning values to different object properties.
# For example, I'll be monitoring a folder for new files and perhaps I'd like to monitor all subfolders, as well. To do that, I'll assign the IncludeSubdirectories property.
$watcher.IncludeSubdirectories = $true

# I also need to specify which folder I'll be monitoring. I do that with the Path property, and since I want the watcher to raise events when one happens, I'll also set the EnableRaisingEvents property to $true.
$watcher.Path = 'C:\<PathToYourFolder>'
$watcher.EnableRaisingEvents = $true

# I now need to define some action to take when the event fires. For simplicity, I'll write output to the console with the name of the path of the file that gets created and the type of event.
# There are different types of events you can "watch," such as new files or modified files, but in this article we're just going to focus on new files.

# We define this action by creating a PowerShell scriptblock. As you can see below, I'm using the '''built-in [$event]''' variable. This is a variable that will be present every time an event fires and contains information such as the file path and the type of event that fired.
$action = {
    $path = $event.SourceEventArgs.FullPath
    $changetype = $event.SourceEventArgs.ChangeType
    Write-Host "$path was $changetype at $(get-date)"
}

# Now that I have the watcher object and the action I'd like to take when a file is created, I then need to register this event.
# To do that, I'll use the Register-ObjectEvent cmdlet and provide it the watcher object we created, as well as the type of action to monitor. In our case, this will be for new files.
Register-ObjectEvent $watcher 'Created' -Action $action
```

Let's now drop a file into the C:\FolderWhereStuffChanges folder and see what happens.

```powershell
$null = New-Item -Path 'C:\PathToYourFolder\file.txt' -ItemType File
```

Our New-Item command didn't return anything since the output was sent to $null, but we did get a message saying the file was created.

```text
C:\PathToYourFolder\file.txt was Created at 08/12/2021 14:30:05
```

This message came from the watcher we created. This will continue to monitor this folder until the PowerShell session ends.

We can view all existing subscribed events by using the Get-EventSubscriber command.

## Remove Watchdog

To remove them, use the Unregister-Event cmdlet.

```powershell
Get-EventSubscriber | Unregister-Event
```

-> At this point, the subscriber has been removed and we're back to where we started.

*Source: <https://mcpmag.com/articles/2019/05/01/monitor-windows-folder-for-new-files.aspx>*
