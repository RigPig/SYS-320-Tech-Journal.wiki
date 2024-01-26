- Cmdlets are native PowerShell commands, not stand-alone executables. Cmdlets perform an action and typically return a Microsoft .NET object
- ScriptProperty: A property defined by script language whose value is the output of a script
- AliasProperty: Defines a new name for an existing property
- NoteProperty: Defines a property that has a static value

Do not expect the default view of a cmdlet to include every property. This is changeable, for example you can pipe for specific properties you want to display. 
- A "method" is a set of instructions that specify an action you can perform on the object returned by the cmdlet.
- Kill method for a Process Object returned by Get-Process cmdlet, terminates a process.
For example, "$notepad = Get-Process notepad
$notepad.Kill()
"
- PowerShell has commands for controlling the flow of execution within your scripts. One of those statements is the switch statement

