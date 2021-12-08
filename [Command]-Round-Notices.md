
## /round-notices end-timer
REQUIRED ARGUMENTS: _timerid [string]_


## /round-notices extend-timer
REQUIRED ARGUMENTS: _timerid [string], addtime [int]_


## /round-notices restart-timer
REQUIRED ARGUMENTS: _timerid [string]_
EXAMPLE COMMAND: `/round-notices restart-timer timerid:SN0GD`     
WHAT IS THIS: _This command_     

### timerid [string]
The user will enter the Round Notices ID located at the bottom of the round notices messages that was being sent in the tournament channel if they need to start back up the timer during an outage.     
Example ID: `SN0GD`     
Image of where the Round Notices ID is located:     
![](https://media.discordapp.net/attachments/888306004809355274/917954729974329434/unknown.png)
     

## /round-notices start-extended
REQUIRED ARGUMENTS: _hours [int], role [role], channel [channel]_     
OPTIONAL ARGUMENTS: _silph [string]_     
EXAMPLE COMMAND: `/round-notices start-extended hours:48 role:@tournament-extended-rounds channel:#silph-tournament-dec9th silph:8ggg`     
WHAT IS THIS: _This command (specifically for rounds that are 1 day or longer in length) is to help tournament staff alert the tournament trainers during the round to communicate. The timer splits in 4 notices: when the round starts, 1/3rd the way through the round, 2/3rd's the way through the round, and at the end of the round. The important tags are the middle notices which explain to trainers that they should have been communicating already, be finished, or they should use the `/dispute` command to settle any issues with the tournament staff._     
     
### hours [int]
The user will enter the number of hours the round will last.
Example Time: `48`
### role [role]
The user will select the role that the bot will tag during the notices sent during the round.     
Example Role: `@tournament-extended-rounds`
### channel [channel]
The user will select the channel that the bot will be posting the notices in during the round.     
Example Channel: `#silph-tournament-dec9th`
### silph [string]
The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     
Example Link: https://silph.gg/t/8ggg/results. The `8ggg` is the code you will be entering.      
Example Code: `8ggg`     
Image of what the silph argument does:     
![](https://media.discordapp.net/attachments/888306004809355274/917955628629127218/unknown.png)


## /round-notices start-live
REQUIRED ARGUMENTS: _minutes [int], role [role], channel [channel]_     
OPTIONAL ARGUMENTS: _silph [string]_      
EXAMPLE COMMAND: `/round-notices start-live minutes:45 role:@tournament-live-rounds channel:#silph-tournament-dec9th silph:8ggg`        
WHAT IS THIS: _This command (specifically for rounds that are 1 hour or less in length) is to help tournament staff alert the tournament trainers during the round to communicate. The timer splits in 4 notices: when the round starts, 1/3rd the way through the round, 2/3rd's the way through the round, and at the end of the round. The important tags are the middle notices which explain to trainers that they should have been communicating already, be finished, or they should use the `/dispute` command to settle any issues with the tournament staff._     
     
### minutes [int]
The user will enter the number of minutes the round will last.
Example Time: `45`
### role [role]
The user will select the role that the bot will tag during the notices sent during the round.     
Example Role: `@tournament-live-rounds`
### channel [channel]
The user will select the channel that the bot will be posting the notices in during the round.     
Example Channel: `#silph-tournament-dec9th`
### silph [string]
The user will enter the Silph 4 character code that identifies the tournament. You can find this on the tournament url.     
Example Link: https://silph.gg/t/8ggg/results. The `8ggg` is the code you will be entering.     
Example Code: `8ggg`     
Image of what the silph argument does:     
![](https://media.discordapp.net/attachments/888306004809355274/917955628629127218/unknown.png)
