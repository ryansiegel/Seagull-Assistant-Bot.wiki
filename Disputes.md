# /dispute
_This command is used when a trainer in a tournament has a dispute in regards to a battle in a match. The trainer will submit the command and add their opponent in the `opponent` argument. After doing this it will open up a private channel with the two trainers and the tournament staff to discuss the outcome of the dispute. Once finished an admin of the server or a tournament staff member will need to do the `/close-dispute` command to close out the channel._     

### Example Command
```
/dispute opponent:melgood711
```    
### Required Arguments
* `opponent` - The user will input the user who is their opponent in the battle they are disputing.       
### Command in Action
![](https://media.discordapp.net/attachments/888306004809355274/919007763793846302/unknown.png?width=697&height=603)

# /close-dispute
_This command is used when an admin of the server or a tournament staff member wants to close out a finished `/dispute` channel._     

### Example Command
```
/close-dispute
```   

# /tournament-items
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
