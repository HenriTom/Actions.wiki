# 🔧 Getting Started

## Installation

1. Download the mod from the [GitHub Releases](https://github.com/HenriTom/Actions/releases) or [Modrinth](https://modrinth.com/mod/actions).

2. Install the mod using [Fabric Loader](https://fabricmc.net/).

3. Launch Minecraft and ensure the mod is active.

## Commands Overview

The command to interact with the mod is `/actions`. Below are some example usages:

**Create a New Action**

`/actions action create myAction`

This creates a new action called `myAction`.

![2024-12-29_11 53 59](https://github.com/user-attachments/assets/10a1a8da-9137-4fac-ae6b-8ad833fcb815)

**Add a Task to an Action**

`/actions action edit myAction task add COMMAND "time set day"`

This adds the task `/time set day` to the action `myAction`.

![2024-12-29_11 54 09](https://github.com/user-attachments/assets/95b582e6-81e5-4b3a-a33c-853715514a9a)

**Call an Action**

`/actions action call myAction`

This executes all tasks associated with `myAction`.

![2024-12-29_11 54 23](https://github.com/user-attachments/assets/17d10e32-9f96-4a1f-a761-11ad362aa78e)

**List All Actions**

`/actions list`

Displays all defined actions.

![2024-12-29_11 54 46](https://github.com/user-attachments/assets/aa0d7259-7b56-4573-bf0a-7f278fd5dbc9)

**Delete an Action**

`/actions action delete myAction`

Removes the action `myAction` from your actions.

![2024-12-29_11 54 57](https://github.com/user-attachments/assets/714a1c59-353e-4dcc-9135-389f0b421478)