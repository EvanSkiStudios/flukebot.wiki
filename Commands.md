Commands are issued like so: `$fb <command>`

## Help
Displays an overview of the available commands and a small description of their uses
<details>
  <summary>Code</summary>
  
```py
class MyHelpCommand(commands.HelpCommand):
    async def send_bot_help(self, mapping):
        help_message = """
For Full documentation see: [The Github Repo](<https://github.com/EvanSkiStudios/flukebot>)
Commands are issued like so: `$fb <command>`
```Here are my commands:
"""
        for cog, commands_list in mapping.items():
            for command in reversed(commands_list):
                help_message += f"`{command.name}` - {command.help or 'No description'}\n"
        help_message += "```"
        await self.get_destination().send(help_message)
```
</details>

## ChangeStatus
Debug command to change the discord activity status of the bot
<details>
	<summary>Code</summary>

```py
@client.command(help="Changes Status Presence")
async def changestatus(ctx):
    print(f"Command issued: Change Status")

    new_activity_status = set_activity()
    await client.change_presence(activity=new_activity_status)

    print(f"Changed Status to: {new_activity_status}")

    await ctx.send("Changed Status")
```
	
```py
def set_activity():
    activity = discord.Game(name="Hello Kitty Island Adventure", platform="steam", type=discord.ActivityType.playing)

    random_integer = random.randint(1, 5)

    match random_integer:
        case 2:
            # Setting `Streaming ` status
            activity = discord.Streaming(name="Programming an AI LLM", url="https://www.twitch.tv/evanskistudios")

        case 3:
            # Setting `Listening ` status
            activity = discord.Activity(type=discord.ActivityType.listening, name='Harry Dacre - "Daisy Bell (Bicycle Built for Two)"')

        case 4:
            # Setting `Watching ` status
            activity = discord.Activity(type=discord.ActivityType.watching, name="Shrek 7")

        case 5:
            activity = None  # Clear status

    return activity
```	
</details>

## ClearHistory
## SaveHistory