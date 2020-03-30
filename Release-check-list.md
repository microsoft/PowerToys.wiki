**Install tests :**
 - install on a clean machine (a clean machine doesn't have the `SuperFancyZones` regkey and the `AppData\Local\Microsoft\PowerToys` folder
 - run all functional tests on the clean machine
 - uninstall PT
 - install a **previous version** on a clean machine
   - create a few FZ custom layouts (one from scratch with no zones, one from scratch with several zones, one from columns template adding a splitter to a column, one from grid template using 4 zones, one from priority grid splitting several times, also use unicode chars in the file names).
   - use PowerRename with history ON
   - install the new PT version and verify the version number in the General Settings
   - using the new version create a layout with extended chars in the name, update to a newer version and make sure FZ works and the editor shows the correct name
   - verify the FZ custom layout is still active
   - use PowerRename and verify history is consistent
   - run all functional tests
   - uninstall PT

**Functional tests:**

 Regressions:  
 - https://github.com/microsoft/PowerToys/issues/1414#issuecomment-593529038
 - https://github.com/microsoft/PowerToys/issues/1524