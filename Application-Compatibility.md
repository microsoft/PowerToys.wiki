Some applications may cause issues and sadly, at times, we can't work around it.

## FancyZones

| Application | Issue # | Why / Possible Workaround |
| --- | --- | --- |
| Application Guard | [#616](https://github.com/microsoft/PowerToys/issues/616) | None (`EVENT_SYSTEM_MOVESIZESTART` is not raised) |
| VMware Workstation Player | [#666](https://github.com/microsoft/PowerToys/issues/666) | None (`EVENT_SYSTEM_MOVESIZESTART` is not raised) |
| Civilization 4 | [#1004](https://github.com/microsoft/PowerToys/issues/1004) | None |
| TWS InteractiveBrokers | [#6771](https://github.com/microsoft/PowerToys/issues/6771) | None |
| Citrix Workspace | [#7135](https://github.com/microsoft/PowerToys/issues/7135) | A comment in the issue has [possible workaround](https://github.com/microsoft/PowerToys/issues/7135#issuecomment-704553358) |
| iLO Integrated Remote Console | [#8067 ](https://github.com/microsoft/PowerToys/issues/8067) | A comment in the issue has [possible workaround](https://github.com/microsoft/PowerToys/issues/8067#issuecomment-728150030) |
| TeamViewer | [#6945](https://github.com/microsoft/PowerToys/issues/6945) | TeamViewer may install display drivers that prevent FZ to be able to set the layout on each monitor independently |
| [WindowsFX](https://www.stardock.com/products/windowfx/) | [#8321](https://github.com/microsoft/PowerToys/issues/8321) | [Detailed explanation](https://github.com/microsoft/PowerToys/issues/8321#issuecomment-742453379) |
| LDPlayer | [#8082](https://github.com/microsoft/PowerToys/issues/8082) | Use secondary mouse button to activate zones instead of `Shift` |
| Runelite | [commnet in #1466](https://github.com/microsoft/PowerToys/issues/1466#issuecomment-635951523) | Partial workaround: Disable its 'custom chrome window' in the runelite settings |
| RemoteApp | [#441](https://github.com/microsoft/PowerToys/issues/441) | None |

### Applications that cause FancyZones Editor to fail to open:

 - RivaTunerStatisticsServer (MSI Afterburner) [#707](https://github.com/microsoft/PowerToys/issues/707)

### Applications that need FancyZones to run elevated:
Since at present FancyZones runs in the same process of PowerToys, these applications require PowerToys to run as administrator in order to be zonable:
 - HWiNFO64 
 - TeamSpeak 3 

 
### Screen capture software: 

Workaround is to add the incompatible application to the FancyZones excluded apps list:

| Application | Issue # | Why / Possible Workaround |
| --- | --- | --- |
| ShareX | [#7291](https://github.com/microsoft/PowerToys/issues/7291) | Add ShareX to the FancyZones excluded apps |
| Screenpresso | [#4478](https://github.com/microsoft/PowerToys/issues/4478) | None |
| Greenshot | [#4373](https://github.com/microsoft/PowerToys/issues/4373) | Recent version seems to not have the compatibility issue |

## Keyboard manager

| Application | Issue # | Why / Possible Workaround |
| --- | --- | --- |
| Avid Pro Tools (2020) | [#7396](https://github.com/microsoft/PowerToys/issues/7396) | They use a lower level hook, possibly driver based |
| Microsoft Mouse and Keyboard Center | [#7328](https://github.com/microsoft/PowerToys/issues/7328) | See [comment](https://github.com/microsoft/PowerToys/issues/7328#issuecomment-730046147) |