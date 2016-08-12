#Arena Setup
A YouTube tutorial of the SandFall arena setup is available [here[ (https://www.youtube.com/watch?v=0niDDXinjvo)

## About the Arena
### Walls
SandFall Arenas need to first have walls surrounding them, so players cannot escape their inevitable doom. Referring to the picture below, create walls for your arena. They can be of any material, and be as big or small as you'd like. They can be as tall as you want, but remember that players will need to be able to reach the ceiling in order to set it on fire.

![](https://proxy.spigotmc.org/45fcd12cebe76033785f9736a314a2ab4520b6d0?url=http%3A%2F%2Fdev.bukkit.org%2Fmedia%2Fimages%2F68%2F558%2F2014-01-24_07.50.47.png)

### Ceiling
Next create the wood ceiling that will support the sand, and will be burned by players during the game. The wood should only cover the inside of the arena. It is recommended to leave one block distance between the arena and the ceiling so light is allowed to enter, but you can place it as high or low as you wish.

Placing the sand for the arena is simple. Place the sand directly on top of the wood ceiling, covering it entirely. There should be enough sand high so that it will fill the inside of the arena when it falls. However, 4 blocks high of sand will successfully kill someone when it falls. Refer to the picture below

Don't worry, the game remembers where the wood and sand are and will restore them after every match.

![](https://proxy.spigotmc.org/476eabacfb457ebf76a54e2298228267cd8d58b3?url=http%3A%2F%2Fdev.bukkit.org%2Fmedia%2Fimages%2F68%2F559%2F2014-01-24_07.51.01.png)

Once you've created the arena as per the above guidelines, move on to the command setup portion.

## Setup
### Selection Tool
In order to make block selections for SandFall, you'll need to use the preconfigured selection tool. By default, the selection tool is the golden shovel. You can change this at any time in the `Plugins/SandFall/config.yml` file and then restarting the server.

To begin setup, execute the command `/sfa setup [name]` - where you replace [name] with the name you want to call the arena. This will begin the arena setup process.

When prompted, use the selection tool to use on a block in order to select it. 

### Wall Point 1
You will first be asked to select the first point of the walls of the arena. We recommend the lowest point of the arena walls be used for the selection point 1.

![](https://proxy.spigotmc.org/94f8fa18cd347278a9d67a011771451844f69c75?url=http%3A%2F%2Fdev.bukkit.org%2Fmedia%2Fimages%2F68%2F564%2F2014-01-24_08.32.55.png)

### Wall Point 2
You will then be asked to select the second point of the arena, being the opposite point of the first, so that the entire range of arena wall. We recommend this be the highest point on the opposite side of the selected wall point 1.

![](https://proxy.spigotmc.org/a052bd6ecc4a4adc1f93080e4f7e5b0e6f2d38f5?url=http%3A%2F%2Fdev.bukkit.org%2Fthumbman%2Fimages%2F68%2F565%2F600x322%2F2014-01-24_08.33.21.png.-m1.png)

### Starting Point
Now go inside the arena. You'll be asked to stand where you want the starting point of the arena to be, and use the selection tool to hit any block. You can click any block, your current location on the block click will be used as the starting point.

![](https://proxy.spigotmc.org/406ed0313fff54ba4060f5da81b9d56523a9a417?url=http%3A%2F%2Fdev.bukkit.org%2Fmedia%2Fimages%2F68%2F566%2F2014-01-24_08.33.42.png)

### Sand Point 1
Like selecting the points for the arena walls, select the first point of the sand on top of the roof ceiling. We again recommend that this is the lowest point

![](https://proxy.spigotmc.org/c371047396a9046f78a308200778869f0d1cc54a?url=http%3A%2F%2Fdev.bukkit.org%2Fthumbman%2Fimages%2F68%2F567%2F600x322%2F2014-01-24_08.34.19.png.-m1.png)

### Sand Point 2
Now select the opposite point of the sand, so that the entire sand on top of the ceiling has been selected. We again recommend that this is the opposite and highest point compared to the sand point #1

![](https://proxy.spigotmc.org/15b1728163b5448a4479abc53c58f04963a75639?url=http%3A%2F%2Fdev.bukkit.org%2Fthumbman%2Fimages%2F68%2F568%2F600x322%2F2014-01-24_08.34.34.png.-m1.png)

### Wood Point 1
Now select one corner of the wood layer on top of the arena.

![](https://proxy.spigotmc.org/4a75d38d7905a0a41792e15b5a128e01ca7a0394?url=http%3A%2F%2Fdev.bukkit.org%2Fthumbman%2Fimages%2F68%2F569%2F600x322%2F2014-01-24_08.34.59.png.-m1.png)

### Wood Point 2
Now select the opposite corner of the wood layer on top of the arena.

![](https://proxy.spigotmc.org/180a69ec558b76fae8a13df10351fc9485fe5ced?url=http%3A%2F%2Fdev.bukkit.org%2Fthumbman%2Fimages%2F68%2F570%2F600x322%2F2014-01-24_08.35.09.png.-m1.png)

### Return Point
Now go to where you'd like the players to be sent after they end their game in the arena. Click any block using the selection tool to select your current location as the return point.

![](https://proxy.spigotmc.org/abfeaeb23df856edd7a54ae5331d308ba1ac3ff2?url=http%3A%2F%2Fdev.bukkit.org%2Fthumbman%2Fimages%2F68%2F572%2F600x322%2F2014-01-24_08.35.29.png.-m1.png)

### Setup Complete
Once you've selected the return point, you'll get a confirmation message from SandFall informing you that the arena was setup successfully. You can now begin to add auto-updating join signs for the arena and/or play within the arena.

#Sign Setup
##Join Signs
SandFall signs are auto-updating join signs that display the current arena information for players. These look great in game lobby's.

### Creating Signs
On a blank sign, make the first line read `[SandFall]` and the second line be the name of the arena (in lower case) you'd like to attach the sign to.

Leave line 3 & 4 are blank. If done properly, you will receive a confirmation message and the sign will update with colors.