## Install tests
 - install a **previous version** on a clean machine (a clean machine doesn't have the `%localappdata%\Microsoft\PowerToys` folder)
 - open the Settings and for each module change at least one option
 - open the FancyZones editor and create two custom layouts:
    - a canvas layout with 2 zones, use unicode chars in the layout's name
    - one from grid template using 4 zones and splitting one zone
    - apply the custom canvas layout to the primary desktop
    - create a virtual desktop and apply the custom grid layout
    - if you have a second monitor apply different templates layouts for the primary desktop and for the second virtual desktop
 - install the new version (it will uninstall the old version and install the new version)
 - verify the settings are preserved and FancyZones configuration is still the same

## Functional tests

 Regressions:  
 - https://github.com/microsoft/PowerToys/issues/1414#issuecomment-593529038
 - https://github.com/microsoft/PowerToys/issues/1524

## General Settings

**Admin mode:**
 - restart as admin and verify FZ can snap an elevated window
 - restart PT and verify it now runs as user
 - restart as admin and set "Always run as admin"
 - restart PT and verify it still runs as admin
 - if it's not on, turn on "Run at startup"
 - reboot the machine and verify PT runs as admin (it should not prompt the UAC dialog)
 - turn Always run as admin" off
 - reboot the machine and verify it now runs as user

**Modules on/off:**
 - turn off all the modules and verify all module are off
 - restart PT and verify that all module are still off in the settings page and they are actually inactive
 - turn on all the module, all module are now working
 - restart PT and verify that all module are still on in the settings page and they are actually working

**Elevated app notification:**
 - run PT as a user
 - open an elevated app (i.e. Task Manager)
 - shift-drag the elevated app window
 - verify that a notification appears
 - restart PT as admin
 - shift-drag the elevated app window
 - verify the notification doesn't appear

## Color Picker
 - TODO

## FancyZones Editor

- Create layouts
  - Create a custom layout from a template.
  - Create a new layout.
- Edit layout settings
  - Edit template layout settings.
  - Edit custom layout settings.
- Edit layout zones
  - Edit grid layout zones. Split zones, merge zones, drag splitters.
  - Edit canvas layout zones size and position.
  - Check `Save and apply` and `Cancel` buttons behavior after editing.
- Check the applied layout after closing the editor.
- Reopen the editor and verify that the last settings weren't reset both for custom and template layouts.
- Screen scaling
  - Change screen scaling, open editor, verify that layouts fit the screen (Canvas layouts may not fit if they were created with a different scaling/resolution).
  - Edit layout zones, verify that split, merge and splitters drag works as before. 

## FancyZones
 - TODO

## File Explorer Add-ons
 - TODO

## Image Resizer
 - TODO

## Keyboard Manager

UI Validation:

  - In Remap keys, add and remove rows to validate those buttons. While the blank rows are present, pressing the OK button should result in a warning dialog that some mappings are invalid.
  - Using only the Type buttons, for both the remap windows, try adding keys/shortcuts in all the columns. The right-side column in both windows should accept both keys and shortcuts, while the left-side column will accept only keys or only shortcuts for Remap keys and Remap shortcuts respectively. Validate that the Hold Enter and Esc accessibility features work as expected.
  - Using the drop downs try to add key to key, key to shortcut, shortcut to key and shortcut to shortcut remappings and ensure that you are able to select remappings both by using mouse and by keyboard navigation.
  - Validate that remappings can be saved by pressing the OK button and re-opening the windows loads existing remappings.

Remapping Validation:

For all the remappings below, try pressing and releasing the remapped key/shortcut and pressing and holding it. Try different behaviors like releasing the modifier key before the action key and vice versa.
  - Test key to key remappings
    - A->B
    - Ctrl->A
    - A->Ctrl
    - Win->B (make sure Start menu doesn't appear accidentally)
    - B->Win (make sure Start menu doesn't appear accidentally)
    - A->Disable
    - Win->Disable
  - Test key to shortcut remappings
    - A->Ctrl+V
    - B->Win+A
  - Test shortcut to shortcut remappings
    - Ctrl+A->Ctrl+V
    - Win+A->Ctrl+V
    - Ctrl+V->Win+A
    - Win+A->Win+F
  - Test shortcut to key remappings
    - Ctrl+A->B
    - Ctrl+A->Win
    - Win+A->B
  - Test app-specific remaps
    - Similar remaps to above with Edge, VSCode (entered as code) and cmd. For cmd try admin and non-admin (requires PT to run as admin)
    - Try some cases where focus is lost due to the shortcut. Example remapping to Alt+Tab or Alt+F4
  - Test switching between remappings while holding down modifiers - Eg. Ctrl+D->Ctrl+A and Ctrl+E->Ctrl+V, hold Ctrl and press D followed by E. Should select all and paste over it in a text editor. Similar steps for Windows key shortcuts.

## PowerRename
 - TODO

## PowerToys Run

 - Enable PT Run in settings and ensure that the hotkey brings up PT Run 
   - when PowerToys is running unelevated on start-up
   - when PowerToys is running as admin on start-up
   - when PowerToys is restarted as admin, by clicking the restart as admin button in settings.
 - Check that each of the plugins is working:
   - Program - launch a Win32 application and a packaged application
   - Calculator - ensure a mathematical input returns a correct response and is copied on enter.
   - Indexer - open a file on the disk.
   - Shell - execute a command. Enter the action keyword `>`, followed by the query, both with and without space.
   - Folder - Search and open a sub-folder on entering the path.
   - Uri - launch a web page on entering the uri.
   - Window walker - Switch focus to a running window.
   - Service - start, stop, restart windows service. Enter the action keyword `!` to get the list of services.
   - Registry - navigate through the registry tree, copy key path, open registry editor. Enter the action keyword `:` to get the root keys.
   - System - test shutdown, sleep, lock, sign out, restart, hibernate, empty recycle bin.
 
 - Validate that the context menu items and corresponding shortcuts work as expected for each of the plugins
   - Run as admin
   - Copy file path
   - Open in console
   - Open containing folder
   - Start, Stop, Restart service
   - Open Services
   - Copy key name
   - Open key in registry editor

 - Disable PT Run and ensure that the hotkey doesn't bring up PT Run.
 
 - Test tab navigation. 

## Shortcut Guide
 - TODO
