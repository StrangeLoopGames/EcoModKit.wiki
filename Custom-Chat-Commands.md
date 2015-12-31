A chat command is when the user types messages into chat like /give LogItem, /unstuck, etc.

You can write custom chat commands by making a ChatCommandHandler on the server which will be auto-hooked and registered with the engine.

It's pretty easy, just make a public class like so:

    
    using System;
    using Eco.Gameplay;
    using Eco.Gameplay.Players;
    using Eco.Shared.Math;

    public class MyCustomChatCommandHandler : IChatCommandHandler
    {
        public bool Process(string command, string args, Player player, bool isAdminPlayer)
        {
            switch (command)
            {
                case "move":
                    var pos = args.Split(new[] { ',' }, 3);
                    player.SetPosition(new Vector3(Convert.ToInt32(pos[0]), Convert.ToInt32(pos[1]), Convert.ToInt32(pos[2])));
                    return true;
            }
            return false;
        }
    }

*When a player types /move 50,40,100 he will be teleported there.*

Return true when the command was handled and false otherwise.  This way we know whether or not to pass the command to the next handler down the chain. You can have as many handlers as you want, so there will be no conflicts between different mods as long as they aren't using the same command string.

Name it something unique and then process commands as shown.  Remember to handle cases like bad user input!