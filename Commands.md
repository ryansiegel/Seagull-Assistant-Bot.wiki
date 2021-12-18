# /advance-round
_This command is used when a the last match in a round is completed, the trainer will run this command and it will tag the tournament staff to advance the round when possible._   

**Example Command:**     
```
/advance round
```   

**Command in Action:**      
![](https://media.discordapp.net/attachments/888306004809355274/921163918284578847/unknown.png)


# /close-dispute
_This command is used when an admin of the server or a tournament staff member wants to close out a finished `/dispute` channel._     

**Example Command:**     
```
/close-dispute
```   


# /dispute
_This command is used when a trainer in a tournament has a dispute in regards to a battle in a match. The trainer will submit the command and add their opponent in the `opponent` argument. After doing this it will open up a private channel with the two trainers and the tournament staff to discuss the outcome of the dispute. Once finished an admin of the server or a tournament staff member will need to do the `/close-dispute` command to close out the channel._     

**Example Command:**     
```
/dispute opponent:melgood711
```    
**Required Arguments:**     
* `opponent` - The user will input the user who is their opponent in the battle they are disputing.       

**Command in Action:**     
![](https://media.discordapp.net/attachments/888306004809355274/919007763793846302/unknown.png?width=697&height=603)


# /ditto-disguises

# /facts
_This command will generate a random fact regarding the selected subject. This is mainly used by Seagull to verify the bot is responding to slash commands sent to the bots server and also replying back from the command sent._

**Example Command:**     
```
/facts facts:seagull
``` 
**Required Arguments:**     
* `facts` - The user will select the category they want a fact generated from.      

**Command in Action:**     
![](https://media.discordapp.net/attachments/888306004809355274/919309122451669042/unknown.png)

# /friends
## add-profile
## search
## search-random

# /nest-pool

# /pvpoke
## rank-list
_This command will give a brief glance at what the www.pvpoke.com rankings page does for the selected 5 ranks in a meta. This will show the Pokemon in the rank and its typing, its suggested moveset and the moves typing, its key wins, and its key losses which also include the rating (how much it wins or loses)._

**Example Command:**
```  
/pvpoke rank-list meta:great ranks:1to5
```
**Required Arguments:**     
* `meta` - Select the meta you would like to see the ranking for.     
* `ranks` - Select the ranks (in 5's) you'd like to view the results of. 

**Command in Action:**     
![](https://media.discordapp.net/attachments/888306004809355274/921136390106927124/unknown.png?width=506&height=603)

## rank-search _[NOT LIVE]_

# /report-nest

# /round-notices
## end-timer
_This command will end a round notice timer early. Upon running this command a end of round message will be posted like normal and kill the current timer._  

**Example Command:**
```  
/round-notices end-timer timerid:5N0GD
```
**Required Arguments:**     
* `timerid` - The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to end a round timer early.     


## extend-timer
_This command is for a tournament staff to extend a round notice timer if the round needs to be extended by a few hours. A notice message will be sent out to the tournament trainers when this happens alerting them that an extension is in place. At the end of this new time, the normal end of round message will appear._ 

**Example Command:**
```      
/round-notices extend-timer timerid:5N0GD addtime:2
```
**Required Arguments:**     
* `timerid` - The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to extend the time remaining for the round timer.   
* `addtime` - The user will enter the number of hours they need to extend the round timer by.  

**Command in Action:**    
![](https://media.discordapp.net/attachments/888306004809355274/921269549498794014/unknown.png)


## restart-timer
_This command is mainly for Seagull. This will restart a round notice timer if a bot outage / restart occurs and will start the timer at its correct time._     

**Example Command:**
```
/round-notices restart-timer timerid:5N0GD
```   
**Required Arguments:**     
* `timerid` - The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to start back up the timer during an outage.
     

## start-extended
_This command (specifically for rounds that are 1 day or longer in length) is to help tournament staff alert the tournament trainers during the round to communicate. The timer splits in 4 notices: when the round starts, 1/3rd the way through the round, 2/3rd's the way through the round, and at the end of the round. The important tags are the middle notices which explain to trainers that they should have been communicating already, be finished, or they should use the `/dispute` command to settle any issues with the tournament staff. This command also has the optional argument `silph` which will pull the remaining matches in the tournament and list them on the notice embeds posted in the tournament channel._    
 
**Example Command:**
```
/round-notices start-extended hours:48 role:@extended-rounds channel:#tournament-dec9th silph:8ggg    
```    
**Required Arguments:**     
* `hours` - The user will enter the number of hours the round will last.    
* `role` - The user will select the role that the bot will tag during the notices sent during the round.     
* `channel` - The user will select the channel that the bot will be posting the notices in during the round.  
   
**Optional Arguments:**     
* `silph` - The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.   
  
**Command in Action:**     
![](https://media.discordapp.net/attachments/888306004809355274/918768298076831784/unknown.png?width=424&height=602)


## start-live
_This command (specifically for rounds that are 1 hour or less in length) is to help tournament staff alert the tournament trainers during the round to communicate. The timer splits in 4 notices: when the round starts, 1/3rd the way through the round, 2/3rd's the way through the round, and at the end of the round. The important tags are the middle notices which explain to trainers that they should have been communicating already, be finished, or they should use the `/dispute` command to settle any issues with the tournament staff. This command also has the optional argument `silph` which will pull the remaining matches in the tournament and list them on the notice embeds posted in the tournament channel._ 
    
**Example Command:**
```
/round-notices start-live minutes:45 role:@live-rounds channel:#tournament-dec9th silph:8ggg    
```    
**Required Arguments:**     
* `minutes` - The user will enter the number of minutes the round will last.    
* `role` - The user will select the role that the bot will tag during the notices sent during the round.     
* `channel` - The user will select the channel that the bot will be posting the notices in during the round.     

**Optional Arguments:**     
* `silph` - The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     

# /set
## admin-channel
## friend-channel
## leaderboard-channel
## tourny-staff
## verify channel

# /toggle
## friend-alerts
### on
### off
## leaderboard-refresh
### on
### off
## verify-alerts
### on
### off

# /tournament-items
## announce-checkin
_This command is used by a tournament staff member to announce a check in code for a tournament._     

**Example Command:**
```
/tournament-items announce-checkin code:7941 role:@battlers channel:#tournament-dec9th silph:8ggg
``` 
**Required Arguments:**     
* `code` - The user will enter the 4 number check in code found on the tournament results page only viewable to TO's.
* `role` - The user will select the role that the bot will tag to announce the check in code.
* `channel` - The user will select the channel that the bot will be posting the check in announcement in.

**Optional Arguments:**     
* `silph` - The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.

**Command in Action:**      
![](https://media.discordapp.net/attachments/888306004809355274/919052454484656158/unknown.png)

## announce-tourny _[NOT LIVE]_

## staff-dispute
_This command is used by a tournament staff member on behalf of a trainer in a tournament that has a dispute in regards to a battle in a match. The tournament staff member will submit the command and add both players in the match in arguments `trainer1` & `trainer2`. After doing this it will open up a private channel with the two trainers and the tournament staff to discuss the outcome of the dispute. Once finished an admin of the server or a tournament staff member will need to do the `/close-dispute` command to close out the channel._   
  
**Example Command:**
```
/tournament-items staff-dispute trainer1:@melgood711 trainer2:@H3ARTofMYST1C
```    
**Required Arguments:**      
* `trainer1` - The tournament staff member will input one of the trainers in the battle that is part of the dispute in this field.
* `trainer2` - The tournament staff member will input the other trainer in the battle that is part of the dispute in this field.

**Command in Action:**     
![](https://media.discordapp.net/attachments/888306004809355274/919048617350807612/unknown.png?width=681&height=603)