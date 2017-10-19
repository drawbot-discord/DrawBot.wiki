# **DrawBot Permission Requirements**  
DrawBot does some really cool things but some of those cool things require elevated permissions  to perform. Below is a list of what permissions are needed and why they're needed.
___
  

Question | Answer
---|---
Embed Links | This one is a simple one. A lot of the outputs from DrawBot is in the form of embeds. `~pc`, `~eris`, `~e621` are just a few commands that use embeds.
Manage Messages | This one is a little less simple. DrawBot has a bunch of commands that immediately delete the command before actually submitting the command. The reason for this is to keep your server looking neat, and to cut down on spam. The main commands that need this permission is any of the `playful` commands, although the `~submit` command also requires it
Ban Members | This on's a little sketchy I'll give you that. But the only reason she needs this permission is to check your server's ban list for the `~serverstat` command. If you don't plan on using this command at all, then no need to give her the permission. But if you're trying to use that command and it's not working this is why.
Manage Nicknames | This one is required by the `~nick` command. The reason is pretty simple. The command changes a user's nickname to a random name/object. If the bot doesn't have the ability to change names, the command won't work.