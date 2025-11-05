# Amount
The number of items in the stack (default: 1)
```yml
amount: 16
```

# Material
The material type of the item (default: STONE)
Use Bukkit Materials: [https://jd.papermc.io/paper/1.21.9/org/bukkit/Material.html](https://jd.papermc.io/paper/1.21.9/org/bukkit/Material.html)
```yml
material: DIAMOND_SWORD
```

# Name
The display name of the item
Supports MiniMessage: https://docs.advntr.dev/minimessage/format.html
```yml
name: "<gold>Legendary Sword"
```

# Lore
A list of strings representing the lore of the item
```yml
lore:
  - "<gray>This sword shines with power"
  - "<blue>Only the chosen one can use it"
```

# Flags
A list of ItemFlags to hide item properties
Reference: https://jd.papermc.io/paper/1.21.4/org/bukkit/inventory/ItemFlag.html
```yml
flags:
  - HIDE_ENCHANTS
  - HIDE_ATTRIBUTES
```

# Glow
Makes the item glow without visible enchantments (default: false)
```yml
glow: true
```

# Custom Model Data
Sets custom model data for resource pack integration (default: 0)
```yml
customModelData: 12345
```

# Actions
Sets [actions](https://github.com/system32developer/SystemCore/wiki/Actions) for the item (only works if the plugin supports it, for more info ask your developer)
```yml
actions: 
  - '[DISPATCH] give %player% diamond 1'
```

# Skull Texture (only for PLAYER_HEAD items)
You can define a skull using:
1) `base:Base64Texture`
2) `texture:SkullTexture`
3) `owner:PlayerName`

# Example: Base64 texture
```yml
skullTexture: "base:eyJ0ZXh0dXJlcyI6ey..."
```

# Example: Texture
```yml
skullTexture: "texture:4347fed1c5f8f91c90e56e7a0a0744b7dc8c4850f745d6faa017a69b43b05421" // example here: https://minecraft-heads.com/custom-heads/head/122695-sunset-tropical-drink
```
# Example: Player owner
```yml
skullTexture: "owner:Notch"
```
