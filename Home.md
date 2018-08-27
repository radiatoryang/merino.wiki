Merino is a Unity Editor plugin that lets you write and test Yarn scripts from inside the editor.

Yarn is a narrative scripting language inspired by [Twine](http://twinery.org/). You can use it for talking to NPCs like in [Night In The Woods](http://www.nightinthewoods.com/), or you could even [make a visual novel with Yarn](https://github.com/radiatoryang/ropework). It's good for most kinds of branching stories or interactive dialogue.

- **NEW TO ALL THIS?** learn [how to write in Yarn](https://github.com/radiatoryang/merino/wiki/How-to-write-in-Yarn)
- **WHY USE MERINO?** read [Merino's design philosophy](https://github.com/radiatoryang/merino/wiki/Merino's-design-philosophy)
- **LOOKING FOR HELP WITH MERINO?** keep scrolling down...

## Merino interface help
![Merino diagram](https://raw.githubusercontent.com/radiatoryang/merino/master/merino_diagram.png)
1. **File Bar.** This is where you can save files, make a new file, or load a file.
     - if you left-click on a .yarn.txt file in the Project tab, Merino will open it
2. **Node Select List.** Select a node to edit, or select multiple nodes if you SHIFT+CLICK or CTRL+CLICK (CMD+CLICK on Mac). You can also search for nodes by name.
     - Create new nodes by pressing "+ NEW NODE" button
     - Rename nodes by left-clicking on an already selected node
3. **Node Edit.** Main writing area. This is where the magic happens! Write dialogue, logic, and commands here.
     - for help with writing Yarn scripts, see ["How to write in Yarn"](https://github.com/radiatoryang/merino/wiki/How-to-write-in-Yarn)
4. **Playtest Preview.** When you playtest a node, Merino will use Yarn Spinner to display text and options here. (Note that Yarn commands will not be executed; this is just a preview.)
     - Node [NODE_NAME] dropdown: displays current node, and lets you jump to any other node
     - View Source button: opens the current node in the Node Edit pane
     - AutoAdvance toggle: will automatically advance dialogue for you, but pause at choices
     - CloseOnEnd toggle: if enabled, will end the playtest session if you reach the end of dialogue
     - Close button: end the playtest session
     - if your Yarn script has an error, the preview will fail. Look in the Console tab for information.

## tech support / troubleshooting
this is free open-source software, so obviously, it's going to be buggy sometimes
- if Merino breaks or spams your console with errors, then restart it:
     1. close the Merino tab
     2. reopen it from the Unity menu bar, **Window > Merino (Yarn Editor)**
- to file a bug report, create a [GitHub Issue](https://github.com/radiatoryang/merino/issues), and make sure to include:
     - your operating system
     - what you were trying to do / how to reproduce the bug
     - the bad thing(s) that happen
     - any screenshots