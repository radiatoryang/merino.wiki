Every Yarn script file is made of chunks called **nodes** (like _passages_ in Twine). The player can only read one node at a time. 

In each node you can show dialogue, run commands, or let players make a choice. Each line is a separate line of dialogue:
```
Robert: Hello world.
Eddie: ... Who are you talking to?
Robert: The world!
```
To make players choose between different nodes, use a **node option** like this: ``[[OptionLabel|Node]]``. So to make the player go to a node called "Cookies" or a node called "Candy", you would write:
```
Do you want cookies or candy?
[[I choose cookies.|Cookies]]
[[I choose candy.|Candy]]
```
IMPORTANT NOTE: By design, Yarn only shows node options at the very end of the node, after all the dialogue is finished.

You can also make players choose an **option** by putting ``->`` before each option. This is called a **shortcut option**. 

When you indent (by pressing [TAB]) on line(s) after a shortcut option, you create a response or branch of dialogue _without creating another node_. You can also indent another set of options and responses.
```
Do you want cookies or candy?
-> I choose cookies.
     What kind of cookies do you want?
     -> Fresh baked cookies.
          Are you saying my cookies aren't fresh?
     -> Chocolate chip cookies.
          No chocolate chip. Don't be so basic.
-> I choose candy.
     Sorry, we don't have any candy.
     It was bad candy anyway.
```

And that's pretty much the basics! If you want to do more, read the Yarn Spinner documentation:
- Yarn Spinner: if/else and variables
- Yarn Spinner: advanced features
