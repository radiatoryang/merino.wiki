Merino is a Unity Editor plugin that lets you write and test Yarn scripts from inside the editor.

Yarn is a narrative scripting language inspired by Twine. You can use it for talking to NPCs like in Night In The Woods, or you could [make a visual novel with Yarn](https://github.com/radiatoryang/ropework). It's good for any kind of branching story.

## how Yarn works
Every Yarn script file is made of chunks called **nodes** (like _passages_ in Twine), and the player can only read one node at a time. In each node you can show dialogue, run commands, or let players make a choice. Each line is a separate line of dialogue. Here's an example:
```
Robert: Hello world.
Eddie: ... Who are you talking to?
Robert: The world!
```
You can also make players choose an **option** by putting ``->`` before each option.
```
Do you want cookies or candy?
-> I choose cookies.
-> I choose candy.
-> I want both!!!
```
To make players choose between different nodes, use ``[[OptionLabel|Node]]``. So to make the player go to a node called "Cookies" or a node called "Candy", you would write:
```
Do you want cookies or candy?
[[I choose cookies.|Cookies]]
[[I choose candy.|Candy]]
```
And that's pretty much the basics! If you want to do more, read the Yarn Spinner documentation:
- Yarn Spinner: if/else and variables
- Yarn Spinner: advanced features

## Merino interface
(image)
1. **File Bar.** This is where you can save files, make a new file, or load a file.
     - if you left-click on a .yarn.txt file in the Project tab, Merino will open it
2. **Node List.** Select a node to edit, or select multiple nodes if you SHIFT+CLICK or CTRL+CLICK (CMD+CLICK on Mac). You can also create new nodes by pressing "+ NEW NODE", or search for nodes by name. You can also rename nodes by left-clicking on an already selected node.
3. **Node Edit.** Main writing area. This is where the magic happens! Write dialogue, logic, and commands here.
4. **Playtest Preview.** When you playtest a node, Merino will use Yarn Spinner to display text and options here. (Note that Yarn commands will not be executed; this is just a preview.)

## tech support / troubleshooting
this is free open-source software, so obviously, it's going to be buggy sometimes
- if Merino breaks or spams your console with errors, then:
     1. close the Merino tab
     2. reopen it from the Unity menu bar, **Window > Merino (Yarn Editor)**
- to file a bug report, create a [GitHub Issue](https://github.com/radiatoryang/merino/issues), and make sure to include:
     - your operating system
     - what you were trying to do / how to reproduce the bug
     - what happens
     - any screenshots
