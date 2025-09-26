> Make sure to install the [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders that you need, using `/papi ecloud download Player`(Player is the placeholder expansion on that examples) and `/papi reload`

# Condition
A simple expression with a supported operator. Supported operators: `==`, `!=`, `<`, `<=`, `>`, `>=`
```yml
condition: "%player_health% > 5"
```

# AND Expressions
You can use `&&` to check multiple conditions that must all be true.
```yml
condition: "%player_health% > 5 && %player_level% >= 10"
```

# OR Expressions
You can use `||` to check if at least one condition is true.
```yml
condition: "%player_name% == Steve || %player_level% == 20"
```

# Mixed Expressions
You can combine `&&` and `||` in the same condition.
```yml
condition: "%player_health% > 5 && %player_level% == 10 || %player_name% == Steve"
```