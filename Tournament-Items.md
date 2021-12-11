# /tournament-items
## announce-checkin
_This command is used by a tournament staff member to announce a check in code for a tournament._     
### Example Command
```
/tournament-items announce-checkin code:7941 role:@battlers channel:#tournament-dec9th silph:8ggg
``` 
### Required Arguments
* `code` - The user will enter the 4 number check in code found on the tournament results page only viewable to TO's.
* `role` - The user will select the role that the bot will tag to announce the check in code.
* `channel` - The user will select the channel that the bot will be posting the check in announcement in.
### Optional Arguments
* `silph` - The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.
### Command in Action
![](https://media.discordapp.net/attachments/888306004809355274/919052454484656158/unknown.png)
## staff-dispute
_This command is used by a tournament staff member on behalf of a trainer in a tournament that has a dispute in regards to a battle in a match. The tournament staff member will submit the command and add both players in the match in arguments `trainer1` & `trainer2`. After doing this it will open up a private channel with the two trainers and the tournament staff to discuss the outcome of the dispute. Once finished an admin of the server or a tournament staff member will need to do the `/close-dispute` command to close out the channel._     
### Example Command
```
/tournament-items staff-dispute trainer1:@melgood711 trainer2:@H3ARTofMYST1C
```    
### Required Arguments
* `trainer1` - The tournament staff member will input one of the trainers in the battle that is part of the dispute in this field.
* `trainer2` - The tournament staff member will input the other trainer in the battle that is part of the dispute in this field.
### Command in Action
![](https://media.discordapp.net/attachments/888306004809355274/919048617350807612/unknown.png?width=681&height=603)