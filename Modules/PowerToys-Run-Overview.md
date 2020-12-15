# Overview

PowerToys Run is a quick launcher for power users that has additional
capabilities without sacrificing performance. It is open source and
modular for additional plugins. Press <kbd>Alt</kbd>+<kbd>Space</kbd> and start typing!  If that shortcut isn't what you like, don't worry, it is fully configurable in the settings.

![Overview](./images/Launcher/QuickStart.gif)

## 1\. Get Started

### 1\.1 Requirements

- Windows 10 version 1903 or higher

### 1\.2 Features

Search for applications, folders, or files
![Searching for apps, folders and files](./images/Launcher/Features.gif)

Search for running processes (previously known as [WindowWalker](https://github.com/betsegaw/windowwalker/))

![Getting running app results](./images/Launcher/FeaturesWindowWalker.gif)

Clickable buttons with keyboard shortcuts

![Using the context menu in results](./images/Launcher/FeaturesButtons.gif)

Invoke Shell Plugin using "\> "

![Using the shell plugin](./images/Launcher/FeaturesShell.gif)

Do a simple calculation using calculator

![Using the calculator](./images/Launcher/FeaturesCalculator.gif)

### 1\.3 Settings

  | **Settings**                        |  **Action**                                                          |
  | ----------------------------------- | -------------------------------------------------------------------- |
  | Open PowerToys Run shortcut         |  The keyboard shortcut to open/hide PowerToys Run |
  | Ignore shortcuts in Fullscreen mode |  When you are in full-screen Run won't be engaged with the shortcut |
  | Maximum number of results           |  Maximum number of results shown without scrolling on PowerToys Run |
  | Clear the previous query on launch  |  When launched, it will be blank rather than highlighting previous search |
  | Disable drive detection warning     |  The warning, if all your drives aren't indexed, will no longer be visible |

### 1\.4 Keyboard Shortcuts

  | **Shortcuts**   |   **Action** |
  | ------------------ | ---------------------------------------------------------------------------------|
  | Alt+Space |         Open or hide PowerToys Run |
  | Esc |               Hide PowerToys Run |
  | Ctrl+Shift+Enter |  (Only applicable to applications) Open the selected application as administrator |
  | Ctrl+Shift+E |      (Only applicable to applications and files) Open containing folder in File Explorer |
  | Ctrl+C |            (Only applicable to folders and files) Copy path location |
  | Tab |               Navigate through the search result and context menu buttons |

### 1\.5 Action key

These will force PowerToys run into only targeted plug-ins.

  | **Action key**   |   **Action** |
  | ------------------ | ---------------------------------------------------------------------------------|
  | `=` | Calculator only. Example `=2+2` |
  | `?` | File searching only. Example `?road` to find roadmap.md |
  | `.` | Installed app searching only. Example `.code` to get Visual Studio Code |
  | `//` | URLs only. Example `//microsoft.com` to have your default browser go to https://microsoft.com |
  | `<` | Running processes only. Example `<outlook` to find all processes that contain outlook |
  | `>` | Shell command only. Example `>ping localhost` to do a ping query |

### 1\.6 System commands

With PowerToys 0.29 and on, there are system level actions you can take now

  | **Action key**   |   **Action** |
  | ------------------ | ---------------------------------------------------------------------------------|
  | `Shutdown` | Shuts down the computer |
  | `Restart` | Restarts the computer |
  | `Sign Out` | Signs current user out |
  | `Lock` | Locks the computer |
  | `Sleep` | Sleeps the computer |
  | `Hibernate` | Hibernates the computer |
  | `Empty Recycle Bin` | Empties the recycle bin |

## 2\. Indexer Settings

If you're indexer settings are not set to cover all drives, you will receive the following warning: 

![Warning](./images/Launcher/indexer_warning.jpg)

You can turn off the warning in settings or click the warning to expand drives that are being indexed! Once you click the warning you will be met with the following screen

![SettingsPage](./images/Launcher/indexer_settings1.jpg)

Click the "Enhanced" mode to enable indexing across your whole PC. Additionally, feel free to add any excluded folders! Finally, if you scroll to the bottom, there's an option to open "Advanced Settings" where you can truly specify what to index

![AdvancedSettings](./images/Launcher/indexer_advancedsettings.jpg)

## 3\. Known Issues

For a list of all known issues/suggestions, check it out
[here](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3AProduct-Launcher).

## 4\. Attribution

[Wox](https://github.com/Wox-launcher/Wox/)

[Beta Tadele's Window Walker](https://github.com/betsegaw/windowwalker)
