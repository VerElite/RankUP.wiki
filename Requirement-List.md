
# Requirements

# Format
```<Requirement> <Integer/String>```


## Money Requirement

```money```,```check-money```

The money requirement is one of the main requirement for rankup. It need Economy plugin supported that attached to Vault only work out.

```money 4000```

This mean player would need $4000 to Rankup and would take away the money from the player.

```check-money 4000```

This mean player would need the $4000 amount of money to rankup without taking away the money from the player.

## XP Level Requirement

```xp-level```,```check-xp-level```

The amount of xp levels a player has.

```xp-level 40```

This mean it would take away the xp level from the player to rankup.

```check-xp-level 40```

This mean it would check if the player has the amount of xp level to rankup.

## Reality PlayTime Requirement

```reality-playtime```

Counts the total of player have played. The date are counts in reality time not in-game's time.

```reality-playtime 3d 2h 34m``` ```3 days 2 hours and 34 minutes```

This mean the player has already been joined for 3days 2 hours and 34 minutes to be able to rankup. The date format should be works to the year. ```reality-playtime 1y 2m 3d 4h 34m 4s```

