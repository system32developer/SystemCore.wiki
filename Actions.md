# Sudo
This action will make the player execute a command as Himself, on the example we will make the player execute the /spawn command
```yml
- '[SUDO] spawn'
```

# Dispatch
This action will make the server execute a command, on the example we will give a diamond to the player
```yml
- '[DISPATCH] give %player% diamond 1'
```

# Broadcast
This action will send a message to everyone
```yml
- '[BROADCAST] <green>%player% <gray>just leveled up!'
```

# Message
This action will send a message to the player only
```yml
- '[MESSAGE] <green>%player% <gray>this is a message for you!'
```

# Message To
This action will send a message to a specific player
```yml
- '[MESSAGE-TO] System32 <green>Hey dude!'
```

# Title
This action will send a title to the player the arguments are separated by ; the first one is the title the second one is the subtitle, the third one is fadeIn the fourth one is stay and the last is the fadeOut
```yml
- '[TITLE] <gold>Hey title!;<green>All is ok!;500;2000;500'
```

# Sound
With this action the player will ear a sound, you can get the Sounds from [here](https://jd.papermc.io/paper/1.21.4/org/bukkit/Sound.html), the second argument is the pitch of the sound
```yml
- '[PLAY_SOUND] ENTITY_PLAYER_LEVELUP 1.5'
```

# Delay
This action will delay the next actions, it is measured in seconds
```yml
- '[DELAY] 2'
```