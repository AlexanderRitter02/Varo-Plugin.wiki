# Table of Contents

* [**`varoworld`**](#varoworld)
* [**`discord-id`**](#discord-id)
* [**`sessions`**](#sessions)
  * [`length`](#length)
  * [`per-week`](#per-week)
  * [`day-limit`](#day-limit)
* [**`start_protection`**](#start_protection)
* [**`login_protection`**](#login_protection)
* [**`min_logout_distance`**](#min_logout_distance)
* [**`coord-post`**](#coord-post)
* [**`border`**](#border)
  * [`mode`](#mode)
  * [`shrink-time`](#shrink-time)
  * [`radius`](#radius)
  * [`end-radius`](#end-radius)
* [**`spectating`**](#spectating)
  * [`enabled`](#enabled)
  * [`only-while-team-online`](#only-while-team-online)
* [**`friendlyfire`**](#friendlyfire)
  * [`enabled`](#enabled-1)
  * [`allow-boost`](#allow-boost)

# Descriptions

### `varoworld`  
Name of the default world. This is where the game takes place.

##### Default
```yaml
varoworld: world
```

---
### `discord-id`
ID of the Discord Channel where deaths, coordinates and other Varo related messages are broadcast to.

#### Example
```yaml
discord-id: 498457217754857482
```
---
### `sessions`
- #### `length`
  Length of a session in **seconds**.
- #### `per-week`
  Maximum sessions that can played in a week.
- #### `day-limit`
  Limit sessions that are allowed per day. If this is set to `0`, this settings is ignored.

#### Default
```yaml
sessions:
  length: 900
  per-week: 15
  day-limit: 4
```

---
### `border`

- #### `mode`
  **What happens when a player logs in outside of the worldborder.**  

  `EDGE` - Teleport to the _nearest safest_ block inside the border  
  `SPAWN` - Teleport to spawn  
  `KILL` - Kill the player  

- #### `shrink-time`
  How many hours until the worldborder arrives at its final size.

- #### `radius`
  The radius of the worldborder in the beginning (maximum).

- #### `end-radius`
  The minimum radius the border is allowed to shrink to.

#### Default
```yaml
border:
  mode: EDGE
  shrink-time: 672
  radius: 5000
  end-radius: 250
```

---
### `start_protection`
The amount of time players do not take damage after the Varo started (in seconds).  
Disable by setting to `0`.

#### Default
```yaml
start_protection: 60
```

---
### `login_protection`
How long a player can't move and doesn't take damage after he joins the server at any time  (in seconds).  
Disable by setting to `0`.

#### Default
```yaml
login_protection: 5
```

---
### `min_logout_distance`
If an enemy player is within this distance, your session is extended by 10 seconds and you get warned.
If outside the distance, you get kicked normally.

#### Default
```yaml
min_logout_distance: 30
```

---
### `coord-post`
Specify the time at which player coordinates get posted automagically.  
It is a list in the following format: `Day, Hour`.

#### Example
```yaml
coord-post:
- Wednesday, 20
- Friday, 18
```

---
### `spectating`
Everything related to players being able to spectate after they are dead.

- #### `enabled`
  Whether spectating is enabled.

- #### `only-while-team-online`
  If enabled, spectators won't be able to join the server or will be kicked if **no team member is online**.  
  This only applies if the team still contains living players.  

  The option was introduced to prevent spectators helping their team by for example staying afk on the server to make crops grow / furnances smelt.

#### Default
```yaml
spectating:
  enabled: true
  only-whil-team-online: true
```

---
### `friendlyfire`
Whether players in the same team can harm each other.

- #### `enabled`
  Friendlyfire is enabled, you can harm team members.

- #### `allow-boost`
  A common pvp tactic is hitting yourself or teammates to knock them closer to the enemy. This is called "boosting".  

  **Enabling `allow-boost` allows friendlyfire in the following circumstances:**
  1. You can hit yourself (e.g. with a bow)  
  2. You can punch your friend if it does less or equal to *1.5 attack damage*. (e.g. bare hand or items)  
  3. (1) and (2) only applies if you won't kill the person  

#### Default
```yaml
friendlyfire:
  enabled: false
  allow-boost: true
```

---
### `name`
Describe

#### Default
```yaml

```