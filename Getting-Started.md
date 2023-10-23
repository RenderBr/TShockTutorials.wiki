# 1.0 - Getting Started
Hey all! This is going to be the first of many "sections" or "chapters" of our guided text tutorials on creating TShock Plugins. **It is recommended to have a basic understanding of C# and it's syntax for this tutorial,** however we will try and keep things as basic as possible, and explain as we go. If you have no knowledge of C#, [please do some learning to get a better understanding of what we are doing](https://www.w3schools.com/cs/index.php).

**First things first**, get your desired IDE set up for .NET 6 development. In this tutorial, we will be using Visual Studio Community 2022. You can download this [here](https://visualstudio.microsoft.com/vs/community/).

When you install Visual Studio, make sure to check this option:
 
![Install .NET environment](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/dcddeff3-b1e4-4122-9691-b16bfd17ac75)

If you don't want to use Visual Studio (or cannot,) you can use one of the following IDEs instead:
* [JetBrains Rider](https://www.jetbrains.com/rider/) (paid)
* [VS Code](https://code.visualstudio.com/) (free)
* [MonoDevelop](https://www.monodevelop.com/) (free)
* [SlickEdit](https://www.slickedit.com/) (free)

**Please keep in mind we will be using Visual Studio for our tutorial! We will not be providing support for any other IDE!**

***
## 1.1 - Creating your project
Now that you've installed an appropriate IDE for TShock, let's begin! Start by creating a project, select a Class Library as your project type. We want to compile our plugin into an assembly file (.DLL) so TShock can load it. Proceed by clicking "Next" in the bottom right corner.

![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/1ab73a7d-2caf-4e10-ae6e-e24c971be1b8)

Next, give your project a name:

![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/bb0df41e-1e68-4664-9e13-fb58fa2596a7)

Lastly, select .NET 6 as your target framework. This is TShock's native version and using any other versions will either cause issues or not work at all!

![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/c49e3fed-40c3-46e1-b850-5177b5889d26)

Then, click "Create" in the bottom right corner. Visual Studio will begin to load your project up...

***

## 1.2 - Setting up a new project
Now, we have our empty project opened up. It should look like this:
![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/d9b9e66f-b810-476e-ac94-b89016b71c53)

While not necessary, you should rename your main class file. Right click on `Class1` and click `Rename`:
![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/df1a4bcd-5a51-4787-85b7-5ff34d625cc5)

A text input box should appear, from here type in a new name. For the sake of this tutorial, we will call it `TShockTutorialsPlugin`. Now that we've renamed our class file, let's install [TShock's NuGet package](https://www.nuget.org/packages/TShock). Right click on your project in the Solution Explorer and click `Manage NuGet Packages`. 

Click the `Browse` tab and type `TShock` into the search bar. Click on this package:
![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/bcc7d6df-cd88-4958-975e-a4e1a958c607)

Please verify you are clicking the right package, as there are lots of outdated TShock NuGet packages. Next up, click the `Install` button that should have just popped up on the right.

![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/382753c8-3c5e-45a4-9f6d-8b2f121794e2)

A couple windows should pop-up, just hit `I Accept` for each one until the package has been installed. This is the only NuGet package we need to get a TShock plugin running! After installing, head to our main plugin class.

***

## 1.3 - Allowing TShock to load our plugin
As of right now, all we have in our main class is a blank new class file:
```csharp
namespace TShockTutorials
{
    public class TShockTutorialsPlugin
    {

    }
}
```

If we compile our plugin, you may notice that TShock does not recognize our plugin at all. This is because we need to give our main class some attributes that lets TShock (more specifically TSAPI) recognize our plugin.

Start by inheriting the `TerrariaPlugin` base class on our main class:

```csharp
namespace TShockTutorials
{
    public class TShockTutorialsPlugin : TerrariaPlugin
    {

    }
}
```

At this point, if you are unfamiliar with C#, you may notice `TerrariaPlugin` is underlined red. This is because it is not currently recognized. We need to tell the compiler we want to use `TerrariaApi.Server`. This is because `TerrariaApi.Server` is where the base class `TerrariaPlugin` is implemented.

If you are using Visual Studio, you can right click on `TerrariaPlugin` and `Quick Actions & Refactoring`. Then click the `using TerrariaApi.Server` option:

![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/230c154d-703f-473d-8c6c-8a12421902eb)

You will notice, this adds a new line at the top of the file: 
```csharp 
using TerrariaApi.Server;
```

Alternatively, if you are not using Visual Studio, you can simply add this line at the top of the file manually.

Now you will notice, `TerrariaPlugin` is no longer underlined red, but our main plugin class is:
![image](https://github.com/RenderBr/tShock-v5-plugins/assets/24498058/7cbba0f6-3659-42e6-9da7-43b0d9181b23)

Visual Studio instructs us that we are not implementing the inherited members from our base class.

You can either use Visual Studios `Quick Actions & Refactoring` to implement them automatically, or add them in yourself. Either way you decide to do it, your file should look like this:

```csharp
using Terraria;
using TerrariaApi.Server;

namespace TShockTutorials
{
    public class TShockTutorialsPlugin : TerrariaPlugin
    {
        public TShockTutorialsPlugin(Main game) : base(game)
        {

        }

        public override void Initialize()
        {

        }
    }
}
```

Please notice that we also need to specify that we are `using Terraria;` in order for us to access the `Main` class.

Next up, we need to add some code so that TShock recognizes our plugin properly. Firstly, above our class definition, add the following annotation:

```csharp
    [ApiVersion(2,1)] // <---- add this
    public class TShockTutorialsPlugin : TerrariaPlugin
```

This tells TSAPI which version of the API we are using, the latest being 2.1. Please note instead of using a period (.) use a comma as a separator for the version number. This is because we are feeding two integer values in, and that is how the version number is parsed. If you enter `2.1`, you will see an error occur. This annotation is required for TSAPI to recognize this as a plugin.

You can then add the following overrides to various information about the plugin. 
```csharp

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

These values are pretty self-explanatory. They are all displayed when the plugin loads in the console file. One thing to note is `Version` can have up to four place values, ex:
```csharp
public override Version Version => new(1,0,1,2); // => represents 1.0.1.2
```

And... we've set up our plugin! As of right now it has no function however if compiled we can add our plugin to any TShock V5 server and it will load up. You can see an output in the console.

***

## 1.4 - Compile your plugin
This is by far the easiest step, and only takes a minute at most. At the top of Visual Studio, hit `Build`, and then `Build Solution`. Allow it to compile your plugin and then right click on your project file (in the Solution Explorer) and click `Open Folder in File Explorer`.

Navigate through the following file paths: ``` bin > Debug > net6.0 ```. In this folder, you will see your plugin assembly. If you want proper logging of errors, copy all files into your TShock instance's `ServerPlugins` folder. When you run the server, you should notice an output notifying you of the plugin's presence.


***


## Conclusion
And that is everything you need to know to get your first TShock plugin setup and recognized by TShock. Although the plugin has no function, the following guides will teach you on how to get 