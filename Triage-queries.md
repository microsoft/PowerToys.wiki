## Untriaged

- [Team follow up needed](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3ANeeds-Team-Response)
- [Triage needed](https://github.com/microsoft/PowerToys/issues?q=is%3Aissue+is%3Aopen+label%3ATriage-Needed)
- [Backlog issues, not backlogged](https://github.com/microsoft/PowerToys/issues?q=is%3Aissue+is%3Aopen+-label%3AIdea-Enhancement+-label%3A%22Idea-New+PowerToy%22+-label%3AResolution-Fix-Committed+-milestone%3ABacklog+)

## Localization issues

- [Loc issues that need followup](https://github.com/microsoft/PowerToys/issues?q=is%3Aissue+is%3Aopen+-label%3A%22Loc-Sent+To+Team%22+-label%3AResolution-Fix-Committed+label%3AArea-Localization+)
   - [File bug against loc team [msft only]](https://ceapex.visualstudio.com/CEINTL/_workitems/create/Feedback?templateId=2e71a1f9-1165-4f4d-8243-cd28668f2f86&ownerId=c2e38d3d-0e9e-429f-955d-6e39fc6f0457)

## Common issues

- [Usual suspect issues](https://github.com/microsoft/PowerToys/wiki/Common-Triage-Issue) - These are items that are asked for a lot and are the main tracking issue

## Watson queries

Catch all
QUERY TEMPLATE
- https://watsonportal.microsoft.com/CabSearch?=&DateTimeFormat=UTC&MaxRows=1000&AppScope_AppVersion=0.25.0.0&Process=*power*’

EXE name
- action_runner.exe
- PowerToys.exe
- PowerToysSettings.exe
   - This is old settings I believe
- FancyZonesEditor.exe
- Microsoft.PowerToys.Settings.UI.Runner.exe
- ColorPicker.exe
- ImageResizer.exe
- PowerRenameUWPUI.exe
- powerlauncher.exe

QUERY TEMPLATE
https://watsonportal.microsoft.com/Application?AppScope_AppName=EXE_NAME&DateRange=Last%2014%20Days&MaxRows=100&AppScope_AppVersion=0.25.0.0

DLL based
- keyboardmanager.dll

QUERY TEMPLATE
https://watsonportal.microsoft.com/Failure/ModuleSearch?FailureSearchText=DLL_NAME&AppScope_AppVersion=0.25.0.0

MIA items
1. how do we catch preview pane / thumbnail?  DLL based query?
2. Installer and MSI variants
   1. in theory catchall will see this
