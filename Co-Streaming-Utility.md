## Introduction

It's a fact that if you are new to streaming or you are not yea a **Twitch Partner** you won't have access to a feature which allow you to co-stream with your friends.

This script was initially developed to help me (as a streamer) to manage my Co-Streaming sessions easily. For months I crossed around streamers hosting co-stream sessions and mostly having to add this feature as a stand-alone command to their bots.

By doing so, this means they(we) would have to edit this stand-alone command (or create a new one) every time a new co-stream session was hosted. 

This is where this script comes to use: it will make use of a single command, with options that can be edited inline, via stream chat easly!

It is needless to say, but I will make this note here: if you don't have the stand-alone version of the bot, you can download it from [Streamlabs Chatbot](https://streamlabs.com/desktop-chatbot). It's also important to note that (so far) the co-streaming hosts resources available here are for Twitch only. Also it's imperative to node the fact that for those hosts being self-hosted services, their support can end anytime. **If you'd like to have a new co-stream host added to this script or found one already added which is not working, please send me an [e-mail](mailto:vonschappler.gaming@gmail.com).**

>### Script Features:
> - Easy commands configuration
> - Auto-message with co-stream service host URL, defined by a timer
> - Game settings within the script settings or via command
> - Log file output with the script usage during a specific stream session


## Reference Guide:

### 1. General Settings

This group is responsible for the general settings from the script which will be controlled by the commands (listed and detailed later in this document). Messages, Co-Stream "host", game and casters you are Co-Streaming with can be set here. Below, there are details on each field of this group:

1.  **Message to send on chat:**

    This field is used to define the message the bot will display in chat whenever the specific command to display the url is used or by the auto-message send by the script. Those are the required parameters for this field:

    ``{caster}``: this will be replaced by the caster/streamer name

    ``{friends}``: this will be replaced by the friends/streamers names

    ``{url}``: this will be replaced by the Co-Streaming url created by the script

    ``{game}``: this will be replaced by the game being played with ``{friends}``

Example of working message:
 ```
{caster} is playing {game} with {friends} Go check them playing together at {url} !
```

> **NOTE:**
> - It's **STRONGLY ADVISED** to add a blank space after ``{url}`` parameter to avoid a broken url creation.


2. **Friends you are streaming with:**

    This field will hold the list of casters the script needs to process in order to create the Co-Stream URL. It's important to note a few things about this:

    - The script will automatically create a url (although it won't enable displaying it on chat) automatically if this field is not empty.
    - If the this field is empty, you need to give a list of casters/friends using the specific command (to be detailed later in this documentation.)
    - Names inside this field must be separated by a blank space as shown below:
    ```
    friend1 friend2 friend3 ... friendN
    ```

3. **Site for co-streaming:**

    This is a dropdown field where the user can select his favorite co-streaming "host". It's important to notice the ( id = x ) (where x is a number) next to the name of the selected "host". This id value (number) can be used to change/update the url using a specific command (which will be explained later in this document).

4. **Custom co-streaming site:**

    This field is is part of an experimental feature. It allows the user to enter a custom/not listed co-streaming provider for the co-stream url creation. The way this field has to be filled will depend on the co-stream provider you want to use. If this field is left with the default value or it's not filled at all, the script will set a link with one of the listed providers.

> **NOTES:**
> - Due to the huge number of co-streaming services out there, there is no way to predict which ones will work correctly with this script.
> - If you have tried any custom provider and it created a broken url, try reverting the settings to any of the listed (and tested) providers.
> - The provider url CANNOT contain the http:// or https:// part of it.

5. **Game to play with friends:**

    This field is used to set up the game which is going to be played during the Co-Stream session. The field also can be left blank or be filled with auto. By leaving it blank or filling it with auto will make the script to get the game played from the caster's Twitch dashboard. It's also possible to change the game via command, as it will be explained later.

### 2. Command Settings

The user can customize the commands used in chat by this script in this group. This group is composed of:

1. **Command to set/enable co-stream url:**

    This command will both set the Co-Stream url defined with the settings defined on a and start the counter for the auto-message display (in case the auto-display message feature is enabled). The user can change it to anything they like and it's important to note here that THIS command can be used ONLY by the caster, editors, and moderators of the channel.

2. **Command to reset the co-stream url:**

    This command works in a similar way to the previous one, but its main function is to disable the Co-Stream url, turning off the auto-display in chat (considering the auto-display feature is enabled). THIS command can be used ONLY by the caster, editors, and moderators of the channel.

3. **Command to set game manually:**

    This command allows the user the possibility of updating the game to be displayed in the message sent on chat when the Co-Stream url is displayed. THIS command can be used ONLY by the caster, editors, and moderators of the channel.

4. **Command to set site manually:**

    This command is used to update the Co-Stream url displayed, changing the Co-Stream "host". THIS command can be used ONLY by the caster, editors, and moderators of the channel.

5. **Command to send co-stream URL on chat:**

    This is the command used by everyone in the channel in order to display the co-stream URL created by this script in chat.

6. **User cooldown (in minutes):**

    This slider is to set user's cooldown of the command defined in **2.5** to avoid spamming the url in chat. The minimum cooldown allowed goes from 0 to is 15 minutes.

> **NOTES:**
> - Casters, editors, and moderators won't be affected by the user cooldown defined on **2.6**.
> - To refrain the permission levels above from "quick" spamming the url it was added a small cooldown of 10 seconds.

> ### Scripts Commands in Action
> Below there is a detailed list explaining how to use each one of the commands from this section. All examples assume the default commands provided with the script.
> - **Setting and/or enabling Co-Stream url:**
>
>   This can be done in two different ways:
>
>   a) Using values saved on script UI (item **1.2**):
>
>```
>   !setcoon
>```
>
>   b) Using custom values or updating a previously created url:
>
> ```
>   !setcoon {casters}
> ```
> ``{casters}`` is a list of casters to be displayed, separated by a blank space, eg.: ``streamer1 streamer2 streamer3``
>
>>**ANSWER:**
>>
>>The bot will send a whisper to the user with either a success or fail message, informing if the co-stream host URL was created or not.
>
> - **Disabling Co-Stream url:**
>```
>   !setcooff
>```
>>**ANSWER:**
>>
>> The bot will send a whisper to the user to inform the co-stream URM was disabled. This mean the script will stop announcing the URL and that all tries to retrieve the link using the chat command will return a default message without the previously created link. This won't prevent any viewer from opening the old created URL and still make use of the co-stream host service to watch other streamers.
>
> - **Updating the game to be displayed in the Co-Stream chat message:**
> 
> This can be done in two diffrente ways:
> a) Retrieving game name from Twitch's caster dashboard or saved on the UI (item **1.5**):
>```
>   !setcogame or !setcogame auto
>```
``auto`` MUST be written with no capital letters in order for this to work
>
> b) Using a new/custom game name:
>```
>   !setcogame {game}
>```
>Everything written after the command will be defined as {game}, so the user don't need to worry about games which names have multiple words
>> **ANSWER:**
>> The answer for this command will be sent to the user whisper and it will depend on the user's input for this command.
> - **Updating the Co-Stream "host":**
> ```
>   !setcosite {id}
>```
> ``{id}``, as already mentioned in **1.3**, is the number reference to the co-stream host service to be used, displayed in the dropdown selector on the script UI
>>**ANSWER:**
>>
>>The answer depends on the id entered. A success or failure message will be sent to the command user's whisper.
>>
>>**NOTE:** With the addtion of the "Custom ( id = 0 )" provider, if you want to use the command to set a custom url, this is how to proceed:
>>
>> - **Using the value saved on the script UI (item 1.4):**
>> ```
>>  !setcosite 0
>>```
>> - **Using a custom provider via chat:**
>>```
>>  !setcosite 0 {custom_provider}
>>```
>> ``{custom_provider}`` must be a link to a co-stream host without the **http://** or **https://** part, eg.: ``kadgar.net/live``
>>```
>>  !setcosite 0 kadgar.net/live
>>```
>> - **Displaying the co-stream url created in chat:**
>>```
>>  !costream
>>```
>>**ANSWER:**
>>
>> The answer depends on the Co-Stream url created. The script also has a default message to be displayed in case no url was set up, due to a syntax error on using any of the commands above or because the command to disable the url was used. If the user of the command is under User Cooldown or the command itself is under cooldown, a whisper is sent to the user informing the command is on cooldown and how many minutes until it can be used again.

