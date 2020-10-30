**Install tests**
 - install on a clean machine (a clean machine doesn't have the `SuperFancyZones` regkey and the `%localappdata%\Microsoft\PowerToys` folder
 - run all functional tests on the clean machine
 - uninstall PT
 - install a **previous version** on a clean machine
   - create a few FZ custom layouts:
      - one from scratch with no zones
      - one from scratch with several zones
      - one from columns template adding a splitter to a column
      - one from grid template using 4 zones and splitting one zone
      - one from priority grid splitting it several times
      - use unicode chars in some of the layout names when testing 0.14.x, don't use unicode when testing 0.15.x
      - apply layouts to all monitors (when migrating from 0.15.x and later, the per-monitor setting should still work)
   - use PowerRename with history ON
   - install the new PT version and verify the version number in the General Settings
   - using the new version create a layout with extended chars in the name, update to a newer version and make sure FZ works and the editor shows the correct name
   - verify the FZ custom layout is still active
   - use PowerRename and verify history is consistent
   - run all functional tests
   - uninstall PT

**Functional tests**

 Regressions:  
 - https://github.com/microsoft/PowerToys/issues/1414#issuecomment-593529038
 - https://github.com/microsoft/PowerToys/issues/1524

**General Settings**

Admin mode:
 - restart as admin and verify FZ can snap an elevated window
 - restart PT and verify it now runs as user
 - restart as admin and set "Always run as admin"
 - restart PT and verify it still runs as admin
 - if it's not on, turn on "Run at startup"
 - reboot the machine and verify PT runs as admin (it should not prompt the UAC dialog)
 - turn Always run as admin" off
 - reboot the machine and verify it now runs as user

Modules on/off:
 - turn off all the modules, save the settings and verify all module are off
 - restart PT and verify that all module are still off in the settings page and they are actually inactive
 - turn on all the module, save the settings and verify all module are now working
 - restart PT and verify that all module are still off in the settings page and they are actually working

Elevated app notification:
 - run PT as a user
 - open an elevated app (i.e. Task Manager)
 - shift-drag the elevated app window
 - verify that a notification appears
 - restart PT as admin
 - shift-drag the elevated app window
 - verify the notification doesn't appear

**PowerToys Run**


 - Enable PT Run in settings and ensure that the hotkey brings up PT Run 
   - when PowerToys is running unelevated on start-up
   - when PowerToys is running as admin on start-up
   - When PowerToys is restarted as admin, by clicking the restart as admin button in settings.
 - Check that each of the plugins is working:
   - Program - launch a Win32 application and a packaged application
   - Calculator - ensure a mathematical input returns a correct response and is copied on enter.
   - Indexer - open a file on the disk.
   - Shell - execute a command. Enter the action keyword `>`, followed by the query, both with and without space.
   - Folder - Search and open a sub-folder on entering the path.
   - Uri - launch a web page on entering the uri.
   - Window walker - Switch focus to a running window.
 - Validate that the context menu items work as expected for each of the plugins
   - Run as admin
   - Copy file path
   - Open in console
   - Open containing folder
 - Disable PT Run and ensure that the hotkey doesn't bring up PT Run.

**Keyboard Manager**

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