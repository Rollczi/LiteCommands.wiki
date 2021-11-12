In plugin main class:
```java
this.liteCommands = VelocityFactory.builder(proxy)
        .command(AdministrationChatCommand.class)
        .register();
```
`AdministrationChatCommand.java`
```java
@Section(route = "ac", aliases = { "adminchat", "ach" } )
@Permission("dev.rollczi.ac")
@UsageMessage("&8 » &cCommand Use&8 » &7/ac <text>")
public class AdministrationChatCommand {

    @Execute
    @MinArgs(1)
    public void execute(CommandSource source, String[] args, ProxyServer proxyServer) {
        Joiner join = Joiner.on(" ").join(args);

        proxyServer.getConsoleCommandSource().sendMessage(textComponent);
        proxyServer.getAllPlayers().forEach(player -> {
            if (!player.hasPermission("dev.rollczi.ac")) {
                return;
            }

            player.sendMessage(Component.text(join));
        });
    }

}
```