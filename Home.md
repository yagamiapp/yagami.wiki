# ![Yagami Banner](https://i.imgur.com/yV7sfeJ.png) 

# Discord Commands
**Here's a list of all the commands you can use in your server**

\* = required parameter
# All Commands
| Command | Description | Parameters / Subcommands |
| ------- | ----------- | ------------------------ |
| **/deregister** | Deregister from the tournament | 
| **/fakejoin** | Fake the bot joining the server | 
| **/info** | Shows info about the bot | 
| **/link** | Links your osu! account to your Discord Account | 
| **/match** | Create a matchup between two teams | * **addlink**: Quick test of message editing<br>
| **/matches** | Create a matchup between two teams | * **create**: Creates a new matchup<br>* **start**: Starts a match<br>
| **/register** | Make a new team and register to the tournament | 
| **/rounds** | Configuring agent for the rounds in your tournament | * **addmap**: Adds a new map to a round<br>* **bulkaddmap**: Adds multiple maps to a round from a spreadsheet<br>* **create**: Create a new round<br>* **edit**: Create a new round<br>* **list**: List the rounds<br>
| **/settings** | Edit global settings for the bot | - **change_nickname**: Change the nickname of users when they link their account, or when they join. Default: true<br>- **linked_role**: The role given to users with a linked account<br>- **player_role**: The role given to users when they are registered to the tournament<br>- **match_results_channel**: The channel in which match messages will be posted<br>
| **/team** | Manage your team as a captain | * **edit**: Edits your team<br>* **invite**: Invite a user to your team<br>* **list**: List the teams<br>* **view**: A summary of your team, or someone elses<br>
| **/tournaments** | Configuring agent for your tournament | * **activate**: Changes which tournament the other commands apply to<br>* **create**: Create a new tournament<br>* **delete**: Deletes a tournament<br>* **edit**: Edits the currently selected tournament<br>* **list**: Lists all tournaments in this guild<br>* **registration**: Toggles the ability for users to register to the tournament<br>
| **/updatecommands** | Updates guild permissions and commands | 
# Match
| Command | Description | Parameters |
| ------- | ----------- | ---------- |
| **/match addlink** | Quick test of message editing | * **link**: The link to the lobby<br>
# Matches
| Command | Description | Parameters |
| ------- | ----------- | ---------- |
| **/matches create** | Creates a new matchup | * **round**: The round acronym<br>* **team1**: Any user from the first team<br>* **team2**: Any user from the second team<br>
| **/matches start** | Starts a match | * **round_acronym**: The acronym of the round to start<br>
# Rounds
| Command | Description | Parameters |
| ------- | ----------- | ---------- |
| **/rounds addmap** | Adds a new map to a round | * **acronym**: The acronym for your round<br>* **identifier**: The identifer for the map e.g. NM1<br>* **map**: The map link or ID<br>- **mods**: A string of mods to add to the map, we'll take it from the identifier by default<br>
| **/rounds bulkaddmap** | Adds multiple maps to a round from a spreadsheet | * **acronym**: The acronym for your round<br>* **identifier_column**: Column of map identifiers e.g. NM1<br>* **id_column**: Column of map IDs<br>
| **/rounds create** | Create a new round | * **acronym**: The acronym for your round<br>- **name**: The name for your round<br>- **best_of**: How many maps in a best of round<br>- **bans**: How many bans each team is allowed in a round<br>
| **/rounds edit** | Create a new round | * **acronym**: The acronym for your round<br>- **name**: The name for your round<br>- **best_of**: How many maps in a best of round<br>- **bans**: How many bans each team is allowed in a round<br>- **show_mappool**: Whether the round's mappool is visible to players or not<br>
| **/rounds list** | List the rounds | 
# Team
| Command | Description | Parameters |
| ------- | ----------- | ---------- |
| **/team edit** | Edits your team | - **name**: The name of the team<br>- **icon_url**: Set a custom icon for your tournament<br>- **color**: Set a custom color for your tournament e.g.(#0EB8B9)<br>
| **/team invite** | Invite a user to your team | * **user**: The user you want to invite<br>
| **/team list** | List the teams | 
| **/team view** | A summary of your team, or someone elses | - **user**: Select a user to view the team of<br>
# Tournaments
| Command | Description | Parameters |
| ------- | ----------- | ---------- |
| **/tournaments activate** | Changes which tournament the other commands apply to | * **acronym**: The acronym of the tournament<br>
| **/tournaments create** | Create a new tournament | * **acronym**: Change the acronym of your tournament<br>- **name**: The name for your tournament<br>- **score_mode**: Changes the way scores are handled in the lobby<br>- **team_mode**: Changes the way users play in the lobby<br>- **force_nf**: NF should be used with all maps<br>- **team_size**: Change the size of the team<br>- **x_v_x_mode**: How many players are playing against eachother<br>- **icon_url**: Set a custom icon for your tournament<br>- **color**: Set a custom color for your tournament e.g.(#0EB8B9)<br>
| **/tournaments delete** | Deletes a tournament | * **acronym**: The acronym of the tournament<br>
| **/tournaments edit** | Edits the currently selected tournament | - **name**: The name for your tournament<br>- **acronym**: Change the acronym of your tournament<br>- **score_mode**: Changes the way scores are handled in the lobby<br>- **team_mode**: Changes the way users play in the lobby<br>- **force_nf**: NF should be used with all maps<br>- **team_size**: Change the size of the team<br>- **icon_url**: Set a custom icon for your tournament<br>- **color**: Set a custom color for your tournament e.g.(#0EB8B9)<br>
| **/tournaments list** | Lists all tournaments in this guild | 
| **/tournaments registration** | Toggles the ability for users to register to the tournament | * **enabled**: Whether registrations are allowed or not<br>
