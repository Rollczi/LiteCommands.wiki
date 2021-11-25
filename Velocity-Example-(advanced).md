In plugin main class:
```java
this.liteCommands = LiteVelocityFactory.builder(proxy)
        .argument(Player.class, new PlayerArgumentHandler(proxy))
        .argument(RegisteredServer.class, new ServerArgumentHandler(proxy))
        .command(ExampleCommand.class)
        .register();
```
`ExampleCommand`
```java
@Section(route = "proxy")
@Permission("dev.rollczi.proxy")
public class ExampleCommand {

    @Execute // on execute /proxy
    public void execute(LiteSender sender) {
        sender.sendMessage("info command");
    }

    @Execute(route = "chat") // on execute /proxy [text...]
    @MinArgs(1)
    public void executeChat(ProxyServer proxy, String[] args) {
        TextComponent message = Component.text(String.join(" ", args));
        proxy.getAllPlayers().forEach(player -> player.sendMessage(message));
    }

    @Section(route = "move")
    @Permission("dev.rollczi.proxy.move")
    public static class Move {

        @Execute // on execute /proxy move
        @PermissionExclude("dev.rollczi.proxy")
        @PermissionExclude("dev.rollczi.proxy.move")
        public void executeMove(LiteSender sender) {
            sender.sendMessage("/proxy move");
            sender.sendMessage("/proxy move -all survival");
            sender.sendMessage("/proxy move -server lobby survival");
        }

        @Execute(route = "-all") // on execute /proxy move -all <server>
        @Required(1)
        public void executeMoveAll(ProxyServer proxy, @Arg(0) RegisteredServer server) {
            proxy.getAllPlayers().forEach(player -> player.createConnectionRequest(server).connect());
        }

        @Execute(route = "-server") // on execute /proxy move -server <server> <server>
        @Required(2)
        public void executeMoveServer(@Arg(0) RegisteredServer from, @Arg(1) RegisteredServer to) {
            from.getPlayersConnected().forEach(player -> player.createConnectionRequest(to).connect());
        }

    }

}

```
`PlayerArgumentHandler`
```java
public class PlayerArgumentHandler implements SingleArgumentHandler<Player> {

    private final ProxyServer proxy;

    public PlayerArgumentHandler(ProxyServer proxy) {
        this.proxy = proxy;
    }

    @Override
    public Player parse(String argument) {
        return Option.ofOptional(proxy.getPlayer(argument))
                .orThrow(() -> new ValidationCommandException(ValidationInfo.CUSTOM, "&cPlayer is offline!"));
    }

    @Override
    public Collection<String> tabulation(String command, String[] args) {
        return proxy.getAllPlayers().stream()
                .map(Player::getUsername)
                .toList();
    }

}
```
`ServerArgumentHandler`
```java
public class ServerArgumentHandler implements SingleArgumentHandler<RegisteredServer> {

    private final ProxyServer proxy;

    public ServerArgumentHandler(ProxyServer proxy) {
        this.proxy = proxy;
    }

    @Override
    public RegisteredServer parse(String argument) {
        return Option.ofOptional(proxy.getServer(argument))
                .orThrow(() -> new ValidationCommandException(ValidationInfo.CUSTOM, "&cServer is not valid!"));
    }

    @Override
    public Collection<String> tabulation(String command, String[] args) {
        return proxy.getAllServers().stream()
                .map(server -> server.getServerInfo().getName())
                .toList();
    }

}
```