# 2.0 - Adding a command
In this tutorial, we will be going through the steps on adding a command. If you are following from the last tutorial, your main plugin class should look like this:

```csharp
using Terraria;
using TerrariaApi.Server;

namespace TShockTutorials
{
    [ApiVersion(2,1)]
    public class TShockTutorialsPlugin : TerrariaPlugin
    {
        public override string Author => "Average";
        public override string Name => "TShock Tutorial Plugin";
        public override string Description => "A sample plugin for educating aspiring TShock developers.";
        public override Version Version => new(1,0);

        public TShockTutorialsPlugin(Main game) : base(game)
        {

        }

        public override void Initialize()
        {

        }
    }
}
```

So... how exactly do you add a command? In our `Initialize()` method, add a singular line to register our command:
```csharp
        public override void Initialize()
        {
            // new Command("permission.nodes", "add.as.many", "as.you.like", ourCommandMethod, "these", "are", "aliases");
            Commands.ChatCommands.Add(new Command("tutorial.command", TutorialCommand, "tutorial", "tcmd"));
        }
```

**Permission nodes** - Added to groups, this is what permits a group, and the users within that group to execute the command

**Our command method** - This will reference a method to run our command's code, and where we will implement functionality

**Aliases** - These are the triggers that users can use to execute the command, ex: `/tutorial` OR `/tcmd` will execute the command in-game

You will notice that our current code has errors, and right now it won't even compile. This is because our command method does not exist. To create one, in Visual Studio, right click the method and click refactorings, then click the option to generate the method:

![image](https://github.com/RenderBr/TShockTutorials/assets/24498058/0f252800-380d-40b0-8a79-4aa0fe77df7c)

We will now see the following method generate in our file:
```csharp
        private void TutorialCommand(CommandArgs args)
        {
            throw new NotImplementedException();
        }
```

Remove the `throw new NotImplementedException();` line, as we will be replacing it with our own code.

Now our command is implemented! However, if you run the command in-game you'll notice it has no function. Let's make our command give the player a random item, and notify them.

We can do it with the following code:
```csharp
        private void TutorialCommand(CommandArgs args)
        {
            // retrieve our player from the CommandArgs object
            var player = args.Player;
            
            // if the player doesn't exist, return (this is done to prevent errors)
            // guards like this should be implemented frequently to avoid exceptions
            if (player == null) return;

            // make sure the player is active and not being run by the server
            if (player.Active && player.RealPlayer) return;

            // create a new Random class, for random number generation
            Random rand = new Random();

            // create a new empty item object
            Item randItem = new Item();

            // get a random item id
            // you will need to add 'using Terraria.ID' to use ItemID
            int randItemID = rand.Next(0, ItemID.Count);

            // turn our newly created item class into our desired item
            randItem.SetDefaults(randItemID);

            // we can also specify a prefix and stack size if we so desire:
            randItem.stack = 128;
            randItem.prefix = PrefixID.Legendary;

            // give our player the item
            player.GiveItem(randItem.type, randItem.stack, randItem.prefix);

            // tell our player
            player.SendSuccessMessage($"You have been given {randItem.stack}x {randItem.Name} ({Lang.prefix[randItem.prefix].Value}!");
        }
```

Now, when a player runs /tcmd or /tutorial, they will be given a random item with a stack of 128, Legendary prefix and will get sent a message informing the user of the item they have been given.

By now, your main plugin class should look like this:

```csharp
using Terraria.ID;
using Terraria;
using TerrariaApi.Server;
using TShockAPI;
using Terraria.Localization;

namespace TShockTutorials
{
    [ApiVersion(2,1)]
    public class TShockTutorialsPlugin : TerrariaPlugin
    {
        public override string Author => "Average";
        public override string Name => "TShock Tutorial Plugin";
        public override string Description => "A sample plugin for educating aspiring TShock developers.";
        public override Version Version => new(1,0);

        public TShockTutorialsPlugin(Main game) : base(game)
        {

        }

        public override void Initialize()
        {
            // new Command("permission.nodes", "add.as.many", "as.you.like", ourCommandMethod, "these", "are", "aliases");
            Commands.ChatCommands.Add(new Command("tutorial.command", TutorialCommand, "tutorial", "tcmd"));
        }

        private void TutorialCommand(CommandArgs args)
        {
            // retrieve our player from the CommandArgs object
            var player = args.Player;
            
            // if the player doesn't exist, return (this is done to prevent errors)
            // guards like this should be implemented frequently to avoid exceptions
            if (player == null) return;

            // make sure the player is active and not being run by the server
            if (player.Active && player.RealPlayer) return;

            // create a new Random class, for random number generation
            Random rand = new Random();

            // create a new empty item object
            Item randItem = new Item();

            // get a random item id
            // you will need to add 'using Terraria.ID' to use ItemID
            int randItemID = rand.Next(0, ItemID.Count);

            // turn our newly created item class into our desired item
            randItem.SetDefaults(randItemID);

            // we can also specify a prefix and stack size if we so desire:
            randItem.stack = 128;
            randItem.prefix = PrefixID.Legendary;

            // give our player the item
            player.GiveItem(randItem.type, randItem.stack, randItem.prefix);

            // tell our player
            player.SendSuccessMessage($"You have been given {randItem.stack}x {randItem.Name} ({Lang.prefix[randItem.prefix].Value}!");
        }
    }
}
```