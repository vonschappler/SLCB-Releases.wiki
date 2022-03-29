## Introduction

This script was initially developed to help me (as a streamer) to manage my Co-Streaming sessions easily. For months I crossed around streamers making Co-Streaming sessions and mostly having to add this feature as a stand-alone command to their bots, "forcing" them to edit the command (or create a new one) every time they wanted to use it with different friends. So, thinking about those streamers (and, of course, on me) I came up with this script for the StreamLabs stand-alone chatbot.

I still don't know IF I will work on a version for the same script for the in-built StreamLabs: OBS bot, but for the moment, considering the ability to develop things for this stand-alone bot, I will keep only with this version.
It is needless to say, but I will make this note here: if you don't have the stand-alone version of the bot, you can download it from their page here. It's also important to note that (so far) the Co-Streaming hosts resources available here are for Twitch only.

Below I will describe some of the features this script actually provides:
 - Easy commands configuration
 - Auto-message with Co-Stream host URL, defined by a timer
 - Game settings within the script settings or via command
 - Log file output with the script usage during a specific stream session

It's now time to take a deep look at this script.

## General Settings

This group is responsible for the general settings from the script which will be controlled by the commands (listed and detailed later in this document). Messages, Co-Stream "host", game and casters you are Co-Streaming with can be set here. Below, there are details on each field of this group:

1) **Message to send on chat:**
    This field is used to define the message the bot will display in chat whenever the specific command to display the url is used or by the auto-message send by the script. Those are the required parameters for this field:
```
    {caster}: this will be replaced by the caster name
    {friends}: this will be replaced by the friends the streamer is streaming with
    {url}: this will be replaced by the Co-Streaming url created by the script
    {game}: this will be replaced by the game being played with {friends}
```
Example of working message:
```
    {caster} is playing {game} with {friends} Go check them playing together at {url} !
```
**Important:** It's STRONGLY ADVISED to add a blank space after {url} to avoid a broken url creation.
2) Friends you are streaming with:
This field will hold the list of casters the script needs to process in order to create the Co-Stream URL. It's important to note a few things about this:
The script will automatically create a url (although it won't enable displaying it on chat) automatically if this field is not empty.
If the this field is empty, you need to give a list of casters/friends using the specific command (to be detailed later in this documentation.)
Names inside this field must be separated by a blank space as shown below:
caster1 caster2 caster3
a.3) Site for Co-Streaming:
This is a dropdown field where the user can select his favorite Co-Streaming "host". It's important to notice the ( id = x ) (where x is a number) next to the name of the selected "host". This id value (number) can be used to change/update the url using a specific command (which will be explained later in this document).

a.4) Custom Co-Streaming site:
This field is is part of an experimental feature. It allows the user to enter a custom/not listed Co-Streaming provider for the Co-Stream url creation. The way this field has to be filled will depend on the Co-Stream provider you want to use. If this field is left with the default value or it's not filled at all, the script will set a link with one of the listed providers.
NOTE:
Due to the huge number of Co-Streaming services out there, there is no way to predict which ones will work correctly with this script. With this in mind, if you have tried any custom provider and it created a broken url, try reverting the settings to any of the listed (and tested) providers. The provider url CANNOT contain the http:// or https:// part of it.
a.5) Game to play with friends:
This field is used to set up the game which is going to be played during the Co-Stream session. The field also can be left blank or be filled with auto. By leaving it blank or filling it with auto will make the script to get the game played from the caster's Twitch dashboard. It's also possible to change the game via command, as it will be explained later.