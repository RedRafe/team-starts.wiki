
# Commands Wiki

This page provides a guide of in-game commands for administrators to manage player teams efficiently. Below you will find a list of available commands, their usage, and a brief description of each.

## In-Game Commands

This guide provides compact information on in-game commands for administrators to manage player teams efficiently.

| Command                            | Parameters                              | Description                                   | Example                         |
|------------------------------------|-----------------------------------------|-----------------------------------------------|----------------------------------|
| `/chain <player_name>`            | `player_name::string`                  | Restricts a player from changing teams.      | `/chain Player1`                |
| `/unchain <player_name>`          | `player_name::string`                  | Allows a player to change teams freely.      | `/unchain Player1`              |
| `/remove <player_name>`           | `player_name::string`                  | Removes a player from their current team.    | `/remove Player1`               |
| `/rename <id> <name>`             | `id::number` ( > 0 )<br>`name::string`| Renames a specified team.                     | `/rename 1 NewTeamName`         |
| `/switch-team <id> <player_name>` | `id::number` (0 for "Player" force)<br>`player_name::string` | Assigns a player to a specified team.        | `/switch-team 2 Player1`        |
| `/set-team-status <value>`        | `value::boolean` (true/false)         | Sets a team to open or closed for recruitment.| `/set-team-status 2 true`       |
| `/teleport-to <planet_name> <player_name?>`        | `player_name::string, player_name::string (optional)` | Teleports a player to a given surface, if it exists. If no player is given, the calling player will be used instead | `/teleport-to naedris Player1`       |

**Important Notes**
- All commands are restricted to **ADMIN** users only.
- Make sure to provide accurate player names and team IDs to avoid errors.

## Detailed breakdown

### 1. `/chain <player_name>`

> @ player_name::string

- **Description:** Restricts a player from changing teams freely.
- **Usage:** This command is for **ADMIN** users only. When executed, the specified player will be unable to change their team until they are unchained.
- **Example:** 
  ```
  /chain Player1
  ```

### 2. `/unchain <player_name>`

> @ player_name::string

- **Description:** Allows a player to change teams freely again.
- **Usage:** This command is also for **ADMIN** users only. It removes the restrictions previously set with the `/chain` command.
- **Example:** 
  ```
  /unchain Player1
  ```

### 3. `/remove <player_name>`

> @ player_name::string

- **Description:** Removes a player from their current team and restricts them to the "Player" force.
- **Usage:** This command will instantly remove the specified player from any team they belong to. They will only be able to play as part of the default "Player" force afterward. This command is restricted to **ADMIN** use.
- **Example:**
  ```
  /remove Player1
  ```

### 4. `/rename <id> <name>`

> @ id::number, must be greater than 0
> @ name::string

- **Description:** Changes the name of a specified team.
- **Usage:** By using this command, administrators can easily rename teams. The `<id>` corresponds to the team you wish to rename, and `<name>` is the new name you want to assign. This command is for **ADMIN** users only.
- **Example:**
  ```
  /rename 1 NewTeamName
  ```

### 5. `/switch-team <id> <player_name>`

> @ id::number, can be 0 ("Player" force) or the respective team number
> @ player_name::string

- **Description:** Assigns a player to a specified team number.
- **Usage:** This command allows administrators to assign a specified player to a team based on its ID. To assign a player to the global Player force, use `0` as the ID. This command is for **ADMIN** users only.
- **Example:**
  ```
  /switch-team 2 Player1
  ```

### 6. `/set-team-status <value>`

> @ value::boolean, true for open, false for closed

- **Description:** Sets a team to open/closed for more recluitment.
- **Usage:** This command allows administrators to set a team to be open/closed for recruitment. This command is for **ADMIN** users only.
- **Example:**
  ```
  /set-team-status 2 true
  ```