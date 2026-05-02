The Ladel is the discord bot interface used to control your (and other's) Key-Intercept settings.

> Note for developers: For security, the ladel is the only system which can WRITE to the key-intercept database, the plugin only has READ permissions.

The ladel is named as a reference to a nickname that the developer used to have. In the [World Techdom Organisation Server](https://discord.gg/tD3xk7WXN4), I was at one point referred to as "Soup-Brained" and as such, named the bot the-ladel as it interacts with my soupy brain.

# Invite Link

The bot can be added to a server or user account from [this link](https://discord.com/oauth2/authorize?client_id=1424790082690220052)

# Command Reference

Most commands follow a similar pattern within their categories, where all commands referring to modes will have an **-enable**, **-disable** and **-set** command. Where the latter is used to configure certain settings (such as type of pet or drones header and footer text), and the former 2 are used to enabling and disabling that mode. The exception to this rule is gag as this is a verb in and of itself.

## Bimbo

### Bimbo-enable

Enables bimbo mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be turned into a bimbo                                          | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

### Bimbo-disable

Disables bimbo mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                      | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be turned back from a bimbo | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Bimbo-set

Accesses the bimbo mode related settings for the target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos settings will be changed | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Bimbo-status

Shows the settings for the users bimbo-mode

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos settings will be viewed        | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

## Gag

### Gag

Enables gag mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be gagged                                                       | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

## Ungag

Disables gag mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                     | Default Value |
| -------------- | -------- | ----------- | ------------------------------- | ------------- |
| target         | Yes      | Server User | The person who will be ungagged | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Gag-status

Shows the settings for the users gag

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos settings will be viewed        | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

## UWU

### uwu-enable

Enables uwu mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be uwued                                                        | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

## uwu-disable

Disables uwu mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                     | Default Value |
| -------------- | -------- | ----------- | ------------------------------- | ------------- |
| target         | Yes      | Server User | The person who will be de-uwued | N/A           |

Publically visible by default: No

DMs target by default: Yes

### uwu-status

Shows the settings for the users uwu

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos settings will be viewed        | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

## Pet

### Pet-enable

Enables pet mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be turned into a pet                                            | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

### Pet-disable

Disables pet mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whom will be turned back from a pet | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Pet-set

Accesses the pet mode related settings for the target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos settings will be changed | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Pet-status

Shows the settings for the users pet-mode

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos settings will be viewed        | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

## Drone

### Drone-enable

Enables drone mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be turned into a drone                                          | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

### Drone-disable

Disables drone mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                      | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be turned back from a drone | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Drone-set

Accesses the pet mode related settings for the target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                             | Default Value |
| -------------- | -------- | ----------- | --------------------------------------- | ------------- |
| target         | Yes      | Server User | The drone whos settings will be changed | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Drone-status

Shows the settings for the users pet-mode

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The drone whos settings will be viewed         | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

### Damage

Decreases the drones health by 1-15 points (capped at 0)

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                   | Default Value |
| -------------- | -------- | ----------- | ----------------------------- | ------------- |
| target         | Yes      | Server User | The drone who will be damaged | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Repair

Increases the drones health by 1-15 points (capped at 100)

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                    | Default Value |
| -------------- | -------- | ----------- | ------------------------------ | ------------- |
| target         | Yes      | Server User | The drone who will be repaired | N/A           |

Publically visible by default: No

DMs target by default: Yes

## Censored

### Censored-enable

Enables censored mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be censored                                                     | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

### Censored-disable

Disables censored mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                      | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whom will be uncensored               | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Censored-set

Accesses the censored mode related settings for the target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos settings will be changed | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Censored-status

Shows the settings for the users censored-mode

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos settings will be viewed        | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

## Rules

### Rules-enable

Enables Rules mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                                                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rules will be enabled                                                | N/A           |
| days           | No       | Number      | The number of days that this will be left on for                                     | Infinity      |
| hours          | No       | Number      | The number of hours that this will be left on for (can spill into days if > 24)      | Infinity      |
| mins           | No       | Number      | The number of minutes that this will be left on for (can spill into hours if > 60)   | Infinity      |
| secs           | No       | Number      | The number of seconds that this will be left on for (can spill into minutes if > 60) | Infinity      |

Publically visible by default: No

DMs target by default: Yes

### Rules-disable

Disables rules mode for a target user

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                            | Default Value |
| -------------- | -------- | ----------- | -------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos rules will be disabled | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rules-status

Shows the settings for the users rules-mode

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos settings will be viewed        | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

### Rules-list

Lists all rules on your account

Who can use this: anyone

| Parameter Name | Required | Type        | Description                                    | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos rules will be viewed           | N/A           |
| silent         | No       | Boolean     | Whether this is invisible to the entire server | False         |

Publically visible by default: Yes

DMs target by default: No

### Rules-config

Returns a link to the web-editor for rules

Who can use this: anyone

### Rule-create-edit

Creates a new rule or edits a rule that already exists

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rules will be edited | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rule-delete

Deletes a rule

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule will be deleted | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rule-toggle

Enables a rule if its disabled, disables it if its enabled

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                          | Default Value |
| -------------- | -------- | ----------- | ------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule will be toggled | N/A           |

Publically visible by default: No

DMs target by default: Yes

## Rule Groups

> Note: Rule groups are still an experimental feature which require more testing

### Rule-group-create-edit

Creates a new rule group or edits a rule group that already exists

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule groups will be edited | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rule-group-delete

Deletes a rule group

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                         | Default Value |
| -------------- | -------- | ----------- | --------------------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos rule group will be deleted          | N/A           |
| delete-rules   | no       | Boolean     | Whether the assoicated rules should also be deleted | false         |

Publically visible by default: No

DMs target by default: Yes

### Rule-group-enable

Enables all rules in the group

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule group will be enabled | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rule-group-disable

Disables all rules in the group

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule group will be enabled | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rule-group-add-rule

Adds a rule to a rule group

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule groups will be edited | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Rule-group-remove-rule

Removes a rule to a rule group

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                                | Default Value |
| -------------- | -------- | ----------- | ------------------------------------------ | ------------- |
| target         | Yes      | Server User | The person whos rule groups will be edited | N/A           |

Publically visible by default: No

DMs target by default: Yes

## Whitelist

> Note: While whitelist is blank, it is treated as a blacklist

### Whitelist-add-dm

Adds a user's dms to your whitelist

Who can use this: You

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos whitelist will be edited | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Whitelist-add-server

Adds a server to your whitelist

Who can use this: You

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos whitelist will be edited | N/A           |
| server_name    | Yes      | String      | The name of the server being added       | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Whitelist-list

Shows all servers and dms in the whitelist

Who can use this: anyone

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whos whitelist will be edited | N/A           |

Publically visible by default: Yes

DMs target by default: Yes

### Whitelist-delete

Deletes an item from your whitelist

Who can use this: You

| Parameter Name | Required | Type        | Description                              | Default Value |
| -------------- | -------- | ----------- | ---------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos whitelist will be edited | N/A           |

Publically visible by default: No

DMs target by default: Yes

## Misc

### Submit

Allows someone access to your Key-Intercept settings.

Who can use this: You

| Parameter Name | Required | Type        | Description                                     | Default Value |
| -------------- | -------- | ----------- | ----------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whom will be receiving access        | N/A           |
| silent         | No       | Boolean     | Whether the user will receive a DM from the bot | false         |

Publically visible by default: No

DMs target by default: Yes

### Revoke

Removes someones access to your Key-Intercept settings.

Who can use this: You

| Parameter Name | Required | Type        | Description                                     | Default Value |
| -------------- | -------- | ----------- | ----------------------------------------------- | ------------- |
| user           | Yes      | Server User | The person whom will be receiving access        | N/A           |
| silent         | No       | Boolean     | Whether the user will receive a DM from the bot | false         |

Publically visible by default: No

DMs target by default: Yes

### Block-sub-control

Blocks a sub from being able to control their own settings

> Note: sub can undo this by running [submit](#submit) on themself.

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                             | Default Value |
| -------------- | -------- | ----------- | --------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos control will be blocked | N/A           |

Publically visible by default: No

DMs target by default: Yes

### Debug-enable

Shows the user's original message at the end of the edited message

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                           | Default Value |
| -------------- | -------- | ----------- | ------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos debug will be enabled | N/A           |

Publically visible by default: No

DMs target by default: No

### Debug-disable

Stops showing the user's original message at the end of the message

Who can use this: users who have been "[submitted](#submit)" to

| Parameter Name | Required | Type        | Description                            | Default Value |
| -------------- | -------- | ----------- | -------------------------------------- | ------------- |
| target         | Yes      | Server User | The person whos debug will be disabled | N/A           |

Publically visible by default: No

DMs target by default: No
