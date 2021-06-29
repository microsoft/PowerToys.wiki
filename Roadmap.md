# Overview

For PowerToys, we are a rapid incubation, open source team aimed to provide power users with ways to squeeze more efficiency out of the Windows 10 shell and customize it for individual workflows. As we see opportunities to help improve everyone's productivity, we will reassess our priority list of work and adjust as needed. We [shared a document](https://github.com/microsoft/PowerToys/wiki/Version-1.0-Strategy) back in February 2020 that outlined what we thought was a good roadmap and list of goals when we started on developing PowerToys into what it is now.

With us sharing the roadmap, we hope to give transparency on what we are going to be focusing on. We'll start picking items off the top of backlog to provide a more agile motion. If you feels strongly on taking on work we haven't started yet, please lets have a discussion and kick off the workflows. We also have the '[help wanted](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3A%22Help+Wanted%22+-label%3AResolution-Fix-Committed)' tag which are other items we feel strongly would be good things for the project but aren't something we're prioritizing. 

We'll also start shifting into a 'preview' and 'stable' mode for our utilities which then will make sure stability is an evergreen item.

## Backlog priority list (in order)

### Road to stabilization

| status | Title | GitHub # | 
|---|---|---|
| Not started | Fix Image Resizer grid in settings when resizing. Stuff can be hidden | [#2813](https://github.com/microsoft/PowerToys/issues/2813) | 
| Investigating | Support ARM processor support | [#490](https://github.com/microsoft/PowerToys/issues/490) |
| Spec'ing | Upgrade prompt with what is new | [#1285](https://github.com/microsoft/PowerToys/issues/1285#issuecomment-679268558) |
| In-progress | Video conference mute utility | [#6246 for remaining work / stability](https://github.com/microsoft/PowerToys/issues/6246) |
| In-progress | Stability for all existing PT | [Watson](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3AWatson) |
| In-progress | Stability for all existing bugs | [Bugs](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+milestone%3A%222020+Stability+Release%22) |
| In-progress | Accessibility work for all PT | [Multiple issues](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3AArea-Accessibility) |
| Complete  | FZ Editor get hotkey layout swap | [#1411](https://github.com/microsoft/PowerToys/issues/1411) |
| Complete | Initial Onboarding / OOBE | [#1285](https://github.com/microsoft/PowerToys/issues/1285#issuecomment-758278155) |
| Complete | PT Run Plugin management screen (enable / disable, additional options) | [#5273](https://github.com/microsoft/PowerToys/issues/5273) |
| Complete | Keystroke elevation issue (PT Run, Shortcut guide, Color Picker) | [#6060](https://github.com/microsoft/PowerToys/issues/6060) |
| Complete | Localization pipeline | [#199](https://github.com/microsoft/PowerToys/issues/199) |
| Complete | FZ Default layout to 3 zone priority grid so it is on by default | [#4292](https://github.com/microsoft/PowerToys/issues/4292) |
| Complete | FZ Editor get multi-mon support | [#1032](https://github.com/microsoft/PowerToys/issues/6435) |

### Best effort for Road to stabilization

These items are dependencies we may not be able to control.

| status | Title | GitHub # | 
|---|---|---|
| Not started | Shortcut Guide v2 | [#890](https://github.com/microsoft/PowerToys/issues/890) |
| Not started | Settings to WinUI3. (including KBM) | [#6715](https://github.com/microsoft/PowerToys/issues/6715) |

### Post-stabilization

1. Migrate UX's to standardize on WinUI 3 [#891](https://github.com/microsoft/PowerToys/issues/891)
1. GIF / Video Screen Record - [#143](https://github.com/microsoft/PowerToys/issues/143)
   1. On-screen overlay of commands / shortcuts - [#981](https://github.com/microsoft/PowerToys/issues/981)
   1. highlight mouse when clicked - no issue
1. Always on top - [#13](https://github.com/microsoft/PowerToys/issues/13)
1. Map to custom keys / diacritic character, not just keycode - [#6976](https://github.com/microsoft/PowerToys/issues/6976)
1. Adjust how fonts Render - [#6918](https://github.com/microsoft/PowerToys/issues/6918)
1. Quick Terminate App - [#322](https://github.com/microsoft/PowerToys/issues/322)
1. Virtual Desktop++ [Multiple issues](https://github.com/microsoft/PowerToys/issues?q=is%3Aopen+is%3Aissue+label%3A%22Product-Virtual+Desktop%22)
1. FancyZone editor v2 [#1032](https://github.com/microsoft/PowerToys/issues/1032)
1. Mac Style "Find cursor" ease of access (shake to find) - [#131](https://github.com/microsoft/PowerToys/issues/131)
1. Paste as plain text - [#1684](https://github.com/microsoft/PowerToys/issues/1684)
1. Screen measuring tool - [#863](https://github.com/microsoft/PowerToys/issues/863)
1. Who has my file in use - [#114](https://github.com/microsoft/PowerToys/issues/114)
1. Support x86 processor - [#602](https://github.com/microsoft/PowerToys/issues/602)
1. Improved Systray flyout/context menu - [#6751](https://github.com/microsoft/PowerToys/issues/6751)
1. Auto-Update feature disabling for enterprise environment - [#2701](https://github.com/microsoft/PowerToys/issues/2701)
1. Add in Monaco based preview pane to boost dev language support - [#1527](https://github.com/microsoft/PowerToys/issues/1527)