## 명령어 등록

Daydream 기존 레거시 서버에서 사용되는 명령어 체계를 사용하지 않고, Minecraft 1.13 이후 탑재된 [Mojang의 명령어 분석기 "Brigadier"](https://github.com/Mojang/brigadier)을 사용할 수 있습니다.

우선 기존의 명령어 등록 방식을 살펴봅시다.

<br>

### 기존 방식

만약 "TestPlugin"이라는 이름의 플러그인에서 명령어를 등록한다고 가정합시다.

`/caramel` 명령어의 정보
 - [`cherry`, `melon`]의 Aliases를 가집니다.
 - `테스트 명령어` 라는 설명(Description)을 가집니다.
 - `caramel.command`라는 권한이 있어야 작동합니다.
 - 권한이 없는 경우 빨간색의 `권한이 없습니다.` 메시지가 출력됩니다.
 - 명령어의 사용법은 `/<command> <string>` 입니다.

위 정보를 바탕으로 명령어를 만듭니다.

<br>

plugin.yml
```yml
...

commands:
  caramel:
    aliases: [ cherry, melon ]
    description: 테스트 명령어
    permission: caramel.command
    permission-message: §c권한이 없습니다.
    usage: /<command> <string>
```

JavaPlugin가 확장된 Main.java
```java
...

@Override
public void onEnable() {
    this.getCommand("caramel").setExecutor(new CaramelCommand());
}
```

CaramelCommand.java
```java
public class CaramelCommand implements CommandExecutor, TabExecutor {

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length == 0) {
            sender.sendMessage(Component.text("사용법: /<command> <string>"));
            return true;
        }

        sender.sendMessage(Component.text("당신이 입력한 메시지: " + args[0]));
        return false;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] args) {
        if (args.length == 0) return Arrays.asList("안녕하세요", "Caramel", "Cherry", "Melon");
        return null;
    }
}
```

<br>

이렇게 명령어를 만들었습니다.

