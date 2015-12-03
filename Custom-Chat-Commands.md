A chat command is when the user types messages into chat like /give LogItem, /unstuck, etc.

You can write custom chat commands by making a ChatCommandHandler on the server which will be auto-hooked and registered with the engine.

It's pretty easy, just make a public class like so:

    public class MyCustomChatCommandHandler : IChatCommandHandler
    {
        public bool Process(string command, string args, Player player, bool isAdminPlayer)
        {
            switch (command)
            {
                case "move":
                    var pos = args.Split(new[] { ',' }, 3);
                    player.Position = new Vector3(Convert.ToInt32(pos[0]), Convert.ToInt32(pos[1]), Convert.ToInt32(pos[2]));
                    return true;
            }
            return false;
        }
    }

Name is something unique and then process commands as shown.  Remember to handle cases like bad user input!