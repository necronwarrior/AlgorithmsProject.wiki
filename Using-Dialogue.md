# Partner Dialogue How-To (Version 01)

## Creating a new Dialogue Asset
1.	Navigate to Content > DialogueSystem > PartnerConversations > Dialogues

2.	Right click in any empty space and select Miscellaneous > Data Table under Create Advanced Asset
  
![](https://i.imgur.com/h3HMhTc.png)

3.	Select Dialogue Structure when asked to pick a structure.

![](https://i.imgur.com/4cQZtIl.png)

4.	You can then edit the newly created asset.

## Editing a Dialogue asset

### Row Name and Line Number
Starting at 0, increment these with every new line
(Example: Row 1‘s name and Line number is 0, Row 2’s name and Line number is 1)
### Variable Check
For use with controllable NPCs. Only run this line of dialogue if the given variable is equal to the given value.
Not fully implemented
### Character Speaking
The name of the character speaking the current line.
### Character Dialogue
The line of dialogue that is shown when the system reaches this line. The size of line is limited, and thus multiple rows of dialogue must be used for longer dialogue.
### Linked Choices
The choices shown after this dialogue has finished. Will be left unused if OnEndGoTo is not set to ChoiceMenu
### Variable Set
For use with controllable NPCs. Set the given variable to the given value when this line is run. 
### On End Go To
What to move onto when a line of dialogue is finished. Putting the line number will move to that line.
EndDialogue will end the current dialogue, ShowChoices will open a choice menu with the linked choices provided.
When a choice is selected from the menu, the dialogue will continue based on the OnEndGoTo value of the choice.
### Sound Event
The wwise event to be called when this line of dialogue is played. Reliant on the wwise implementation for any functionality.
### Time Length
How long the line is displayed on screen for before moving on to the next one. Lines shown as choices do not use this variable, as they are on screen until one is selected.
### Related Object Tag
The tag of any object that will be affected by this line of dialogue.
### Called Event Name
The name of the event called on any objects related via tags.
### Sound to Play
Temporary, and will be removed with the integration of wwise. Plays the given sound at the players location when this line is run. If left empty, does nothing.
