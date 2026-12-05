OSRS Bingo Bot
by: Benerman

This bot is utilized to help manage and make the moderating process simple for Old School Runescape Bingos that our clan hosts.
We have a server that we maintain and build out the functionality of this bot as needs arise.

The bot uses "/" slash commands

My deployment changes make it so pushing commit to github rebuilds the docker container with updated code, so sorry for spam.


Listing out the commands that the bot uses and the simple use cases below(if required)

# Configuring Bingo Settings Commands

## Essential Commands

### /upload_tiles <sheet_link: str> <process_sheet: bool = True>
Sets the tiles for the bingo game using a PUBLIC Google Sheet.
Provide the FULL URL link to the Google Sheets document containing the tile data.
settings['items'] will get updated with the new tile URL.
If process_sheet is True, the sheet will be processed and the settings will be updated.
Blank rows are skipped. If the link includes a `gid=`, that sheet tab is used, otherwise the first tab.

Normal bingo sheets have the columns: name, description, points (optional).
Tiles are placed on the card in the order of the board layout (see /board_layout). On the default 5x5 card they are read
left to right, top to bottom: rows 1-5 of the sheet are A1-E1, row 6 is A2, and so on. No location column is needed.
Tiles without a points value are worth `default_tile_points` (see /score config).

    Example of Normal Bingo Template is:
    https://docs.google.com/spreadsheets/d/1zkhEsUOME7lRTQ8m5n3puieyKJsG3fcqiiTonQQwWoA/edit?usp=sharing

    Example of Candyland Bingo Template is:
    https://docs.google.com/spreadsheets/d/1-S-m4r3JCMdzbc-AfBCaUDPQO08SQWC0vjcwO44kHBg/edit?usp=sharing

    Parameters:
    - sheet_link (str): The FULL URL link to the Google Sheets document containing the tile data.
    - process_sheet (bool, optional): Whether to process the sheet and update the settings. Defaults to True.

### /create_team_channels <team_name: str>
Creates the team's category (named after its display name) and team-specific channels of the tile lists(settings['items']).
The category's ID is saved, so the bot finds it even if it is renamed.
If the team already has a category, only the channels it is missing are added (for example after loading new tiles with /upload_tiles).
Existing channels are never changed or removed, and the category's permissions are left as they are. Channel names are compared
ignoring case and punctuation. With /brief_teams_channels enabled, tile channels aren't part of the list, so none are added.
Adds to channel descriptions and posts message of the tile description.
Adds some other basic channels specified:
    - DEFAULT_CHANNELS = ["chat", "bingo-card", "drop-spam", "pets", "voice-chat"]
    - CANDYLAND_DEFAULT_CHANNELS = ["chat", "bingo-card", "dice-roll", "photo-dump", "voice-chat"]

    "drop-spam" gets a webhook generated and posted to the channel.

    Parameters:
    - team_name (str): The name of the team for which channels will be created.

### /post_tiles
Posts the tiles to the #tile-list channel in the guild if it doesn't exist. Updates if it does.
Uses the stored settings to get the proper channel and message ID, looks it up if it doesn't exist.
Uses the settings.json file to get the tiles(settings['items']).


### /post_bingo_card <for_all_teams: bool = False> <team_name: Optional[str] = None>
Posts a bingo card image in the corresponding team's Bingo Card Channel. Works in every bot mode.
Each team's card is also posted in #bingo-boards, one message per team, and that message is edited whenever the
team's card is posted or redrawn (marking, unmarking, undo or an approved submission). The channel is found by
`bingo_boards_channel_id` in settings.json, otherwise by the name `bingo-boards`. If neither is found, the reply says the channel can't be found.

    Parameters:
    - for_all_teams: A boolean indicating whether to post the bingo card for all teams or not. Default is False.
    - team_name: The name of the team for which to post the bingo card. Default is None. Only required if NOT for_all_teams

### /mark_specific_tile_completed <team_name: str> <location: str>
Marks a tile as completed for a specific team, adds the tile's points (plus any line or blackout bonus),
redraws the Bingo Card, updates #score-board and posts the change in the team's chat channel.
Uses the board layout from /board_layout (default 5x5), requires /set_image_bounds to properly display within image correctly
Table Columns and Rows are labeled like Excel, Columns A, B, C... with Rows 1, 2, 3...
/mark_specific_tile_completed team_name: Team 1 location: A2

    Parameters:
    - team_name (str): The name of the team.
    - location (str): The location of the tile in the Bingo Card.

### /unmark_tile_completed <team_name: str> <location: str>
Unmarks a completed tile, takes back its points (and any line or blackout bonus it was part of) and redraws the Bingo Card.

### /board_layout [rows] [columns] [tiles] [reset]
Shows or changes the normal bingo card's grid and which cells are tiles. The default is 5x5 with a tile in every cell.
- rows / columns: grid size, 1-10 (columns A-J). Changing the size without `tiles` makes every cell a tile.
- tiles: the tile cells in sheet order, e.g. `A1 C1 B2 A3 C3`. Sheet row 1 is the first cell listed, and so on. `all` means every cell.
- reset: go back to the default 5x5 board.

Lines for `line_bonus` are rows, columns and (on a square grid) diagonals made up entirely of tiles. On the X board above
only the two diagonals count. Blackout means every tile in the layout. Set `line_bonus` to 0 in /score config to turn line bonuses off.
The layout can't be changed while a team has completed tiles or a submission is pending. /reset_bingo_settings keeps the layout.

    Example, a 3x3 card with tiles on the diagonals only:
    /board_layout rows: 3 columns: 3 tiles: A1 C1 B2 A3 C3

### /update_score
Updates the score in the #score-board channel, 
Uses the settings['total_teams'] to display teams
Uses the stored settings to get the proper channel and message ID, looks it up if it doesn't exist.

### /update_tiles_channels <team_name: str>
Updates the channels' tiles for a specific team.
Edits existing message in the channel and updates channel description.
Used if there are changes to the tiles after the game has started.
Updates only team specified.

    Parameters:
    - team_name (str): The name of the team.

### /default_bingo_card  <team_name>
Posts the default bingo card image in the specified team's Bingo Card Channel.

### /change_team_name <team_name: str> <new_team_name: str>
Changes the team's display name and renames its category. Pick the team from the list (it shows display names).
If the team has no category yet, only the name is changed and /create_team_channels will use it.

    Parameters:
    - team_name (str): The current name of the team to be changed.
    - new_team_name (str): The new name for the team.

### /delete_team <team_name: str>
Deletes the team's category and all its channels, resets its display name and forgets the saved category.
Prompts for user's confirmation on bot's response before deleting the channels.

    Parameters:
    - team_name (str): The name of the team whose channels are to be deleted.

### /version <bingo_version: bool = False> <candyland: bool = False>
Views or updates the bot version based on the provided parameters
Both options are optional, if none are provided as True, current version is displayed.

    Parameters:
    - bingo_version: A boolean indicating whether to set the bot version to "normal" (True) or not (False).
    - candyland: A boolean indicating whether to set the bot version to "candyland" (True) or not (False).

### /sync
Synchronizes the command tree with the bot.

## Bingo Settings Commands

### /set_tile <team_name: str> <tile: int>
Sets the current tile or score for a given team in the OSRS Bingo Discord Bot.

    Parameters:
    - team_name (str): The name of the team for which to set the tile.
    - tile (int): The tile number or score to set for the team.

### /set_previous_tile <team_name: str> <tile: int>
Sets the previous tile/score for a given team in the settings.

    Parameters:
    - team_name (str): The name of the team.
    - tile (int): The number or score of the previous tile.

### /reset_bingo_settings
Resets the bingo settings for all teams.

### /update_total_teams <total_teams: 1-7>
Updates the number of active teams in the settings and sends a response message.

    Parameters:
    - total_teams (int): The new number of active teams.

### /upload_board_image <file: discord.Attachment>
Uploads a board image and updates the default Bingo Card Image for all teams.

    Parameters:
    - file (discord.Attachment): The image file to be uploaded.

### /set_image_bounds [x] [y] [x_left_offset] [x_right_offset] [y_top_offset] [y_bottom_offset] [gutter]
Sets where the tile grid sits on the normal mode bingo card image. The grid is split into the rows and columns from /board_layout.
All values are in pixels and default to 0. The reply shows the tile size and grid position the bot will use, and warns if the grid goes past the image.

    Parameters:
    - x: Width of the tile grid. 0 = the image width minus x_left_offset and x_right_offset.
    - y: Height of the tile grid. 0 = the image height minus y_top_offset and y_bottom_offset.
    - x_left_offset: From the image's left edge to the grid.
    - x_right_offset: From the grid to the image's right edge. Only used when x is 0.
    - y_top_offset: From the image's top edge to the grid.
    - y_bottom_offset: From the grid to the image's bottom edge. Only used when y is 0.
    - gutter: Space between tiles (0 if they touch).

    Example, a 1200x1200 image with the grid 128px from the left, 133px from the right and 163px from the top and bottom:
    /set_image_bounds x_left_offset: 128 x_right_offset: 133 y_top_offset: 163 y_bottom_offset: 163

## Scoring Commands

A team's score is its points in normal bingo, and its tile in candyland / chutes and ladders.
Every change is logged with who made it and why, refreshes #score-board, and is posted in the team's chat channel.
#score-board ranks the teams and shows how far each is behind the leader.

### /score add <team_name> <points> [reason]
Adds points. In candyland / chutes and ladders this moves the team forward (no tile channel is created).

### /score remove <team_name> <points> [reason]
Removes points (never below 0). In candyland / chutes and ladders this moves the team back.

### /score set <team_name> <points> [reason]
Sets the score. /set_tile does the same and is also logged.

### /score undo <team_name>
Undoes the team's last score change. Undoing a tile mark also unmarks the tile and removes any bonus it gave.

### /score history <team_name> [count]
Shows recent score changes (only to you). Undone changes are struck through.

### /score config [default_tile_points] [line_bonus] [blackout_bonus] [approvals_required] [show_tile_count]
Shows or changes scoring settings. Point and bonus changes only affect tiles marked afterwards.
- default_tile_points: points for tiles with no points value in the sheet (default 1)
- line_bonus: extra points for each completed row, column or diagonal (default 0 = off)
- blackout_bonus: extra points for completing every tile in the board layout (default 0 = off)
- approvals_required: how many different moderators must approve a /submit (default 1)
- show_tile_count: show tiles completed on #score-board in normal bingo, counted against the tiles loaded, up to the number of tiles in the board layout (default on)

## Submissions

### /submit <proof: image> [tile] [note]
Players submit a screenshot from the tile's channel. The tile is worked out from the channel,
or given with `tile` (a location on the board layout such as A1, or the tile number in candyland / chutes and ladders).
The submission is sent to #submissions (or #bot-commands if there is no #submissions channel) with Approve and Reject buttons.
Only Bingo Moderators can use the buttons, and they keep working after the bot restarts.
- Approve: once enough different moderators approve (a player can't approve their own), the tile is marked completed.
  In normal bingo this adds the points, redraws the Bingo Card and updates #score-board.
- Reject: asks for a reason, which is sent to the player.

### /pending_submissions
Lists submissions waiting for review with links to them.

## Role Related Commands

### /add_team_role <team_name: str> <members: str>
Adds a team role to the specified members.
Specify team name and @ the users to add the role to.
members: @user1 @user2 @user3

    Parameters:
    - team_name (str): The name of the team to add the role for.
    - members (str): A string containing the mentions of the members to add the role to.

### /spectators <members: str> <unassign: bool = False>
Assigns or unassigns the "spectator" role to the specified members.
Use of @everyone will assign/unassign the role to all members in the server.
Specify the unassign parameter to remove or add the role. The default is to add the role(Unassign = False).
members: @user1 @user2 @user3

    Parameters:
    - members: A string containing the mentions of the members to assign/unassign the role to.
    - unassign: A boolean indicating whether to unassign the role (default: False).

### /clear_team_role <team_name: str>
Disbands a team by removing the corresponding role from all members in the guild.

    Parameters:
    - team_name (str): The name of the team to disband.

### /close_server
Closes the server by removing all 'spectators roles' and 'Rules Accepted' roles effectively limiting all access to non 'Bingo-Moderator'.

## Candyland Style Specific Commands


### /roll
Rolls the dice for a team in the bingo game.
uses roll_dice() to get a random number between 1 and DICE_SIDES
Requires the user to have the appropriate team role and be in the correct channel: roll_channel.
Updates the team's current tile, previous tile, and roll history in the settings.
Creates a new channel for the newly rolled tile and posts the tile information in the channel.

### /reroll
Rerolls the dice for a team in the bingo game.
Requires the user to have the appropriate team role and be in the correct channel: roll_channel.
Uses previous tile and roll to determine the new tile.
5/2/24 - Currently can reroll the same tile that it is on. This needs to be updated.
Updates the team's current tile, previous tile, and roll history in the settings.
Creates a new channel for the newly rolled tile and posts the tile information in the channel.

### /configure_team_reroll <team_name: str>
Prompts the user to Give or Revoke reroll by responding to bot's message

    Parameters:
    - team_name (str): The name of the team to set the reroll configuration for.

### /check_roll_enabled
Checks if rolling is enabled and displays status.

### /toggle_rolling
Toggles the rolling functionality for the bot based on user interaction with bot response.
User has option to disable rolling or enable rolling by clicking button on bot's response.
