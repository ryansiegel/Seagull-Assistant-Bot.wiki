# /round-notices

## end-timer
### About Command
**EXAMPLE COMMAND:** `/round-notices end-timer timerid:SN0GD`    
This command will end a round notice timer early. Upon running this command a end of round message will be posted like normal and kill the current timer.       

### Command Arguments
**REQUIRED ARGUMENTS:** `timerid`     

**timerid**     
The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to end a round timer early.     
**Example ID:** `SN0GD`     
**Image of where the Round Notices ID is located: **    
![](https://media.discordapp.net/attachments/888306004809355274/917954729974329434/unknown.png)


## extend-timer    
REQUIRED ARGUMENTS: `timerid`, `addtime`    
EXAMPLE COMMAND: `/round-notices extend-timer timerid:SN0GD addtime:2`     
WHAT IS THIS: _This command is for a tournament staff to extend a round notice timer if the round needs to be extended by a few hours. A notice message will be sent out to the tournament trainers when this happens alerting them that an extension is in place. At the end of this new time, the normal end of round message will appear._     

**timerid**     
The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to extend the time remaining for the round timer.     
Example ID: `SN0GD`     
Image of where the Round Notices ID is located:     
![](https://media.discordapp.net/attachments/888306004809355274/917954729974329434/unknown.png)
### addtime
The user will enter the number of hours they need to extend the round timer by.     
Example Time: `2`

## restart-timer
REQUIRED ARGUMENTS: `timerid`    
EXAMPLE COMMAND: `/round-notices restart-timer timerid:SN0GD`     
WHAT IS THIS: _This command is mainly for Seagull. This will restart a round notice timer if a bot outage / restart occurs and will start the timer at its correct time._     

**timerid**     
The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to start back up the timer during an outage.     
Example ID: `SN0GD`     
Image of where the Round Notices ID is located:     
![](https://media.discordapp.net/attachments/888306004809355274/917954729974329434/unknown.png)
     

## start-extended
REQUIRED ARGUMENTS: `hours`, `role`, `channel`     
OPTIONAL ARGUMENTS: `silph`     
EXAMPLE COMMAND: `/round-notices start-extended hours:48 role:@tournament-extended-rounds channel:#silph-tournament-dec9th silph:8ggg`     
WHAT IS THIS: _This command (specifically for rounds that are 1 day or longer in length) is to help tournament staff alert the tournament trainers during the round to communicate. The timer splits in 4 notices: when the round starts, 1/3rd the way through the round, 2/3rd's the way through the round, and at the end of the round. The important tags are the middle notices which explain to trainers that they should have been communicating already, be finished, or they should use the `/dispute` command to settle any issues with the tournament staff. This command also has the optional argument `silph` which will pull the remaining matches in the tournament and list them on the notice embeds posted in the tournament channel._     
COMMAND IN ACTION:     
![](https://media.discordapp.net/attachments/888306004809355274/918768298076831784/unknown.png?width=424&height=602)
     
### hours
The user will enter the number of hours the round will last.    
Example Time: `48`
### role
The user will select the role that the bot will tag during the notices sent during the round.     
Example Role: `@tournament-extended-rounds`
### channel
The user will select the channel that the bot will be posting the notices in during the round.     
Example Channel: `#silph-tournament-dec9th`
### silph
The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     
Example Link: https://silph.gg/t/8ggg/results. The `8ggg` is the code you will be entering.      
Example Code: `8ggg`     
Image of what the silph argument does:     
![](https://media.discordapp.net/attachments/888306004809355274/917955628629127218/unknown.png)


## start-live
REQUIRED ARGUMENTS: `minutes`, `role`, `channel`    
OPTIONAL ARGUMENTS: `silph`      
EXAMPLE COMMAND: `/round-notices start-live minutes:45 role:@tournament-live-rounds channel:#silph-tournament-dec9th silph:8ggg`        
WHAT IS THIS: _This command (specifically for rounds that are 1 hour or less in length) is to help tournament staff alert the tournament trainers during the round to communicate. The timer splits in 4 notices: when the round starts, 1/3rd the way through the round, 2/3rd's the way through the round, and at the end of the round. The important tags are the middle notices which explain to trainers that they should have been communicating already, be finished, or they should use the `/dispute` command to settle any issues with the tournament staff. This command also has the optional argument `silph` which will pull the remaining matches in the tournament and list them on the notice embeds posted in the tournament channel._     
     
### minutes
The user will enter the number of minutes the round will last.    
Example Time: `45`
### role
The user will select the role that the bot will tag during the notices sent during the round.     
Example Role: `@tournament-live-rounds`
### channel
The user will select the channel that the bot will be posting the notices in during the round.     
Example Channel: `#silph-tournament-dec9th`
### silph
The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     
Example Link: https://silph.gg/t/8ggg/results. The `8ggg` is the code you will be entering.     
Example Code: `8ggg`     
Image of what the silph argument does:     
![](https://media.discordapp.net/attachments/888306004809355274/917955628629127218/unknown.png)
