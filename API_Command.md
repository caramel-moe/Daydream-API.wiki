# 명령어 등록

Daydream 기존 레거시 서버에서 사용되는 명령어 체계를 사용하지 않고, Minecraft 1.13 이후 탑재된 [Mojang의 명령어 분석기 "Brigadier"](https://github.com/Mojang/brigadier)을 사용할 수 있습니다.

우선 기존의 명령어 등록 방식을 살펴봅시다.

<br>

## 기존 방식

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
```
(이 명령어는 Bukkit에 명령어가 등록되면 다음과 같은 형태로 사용할 수 있습니다)
 - /caramel
 - /testplugin:caramel
 - /cherry
 - /testplugin:cherry
 - /melon
 - /testplugin:melon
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

이러한 형태로 등록되는 명령어의 단점은 Argument(인수)가 많아질수록 IF 지옥이 펼쳐질 가능성이 높으며, onTabComplete와 onCommand를 따로 처리해 주어야합니다.
또한 int, double, boolean 형식의 Argument(인수)를 받아야하는 경우 명령어 개발자가 직접 예외 처리를 해주어야하는 불편함이 있습니다.

그래서 등장하게 된 것이 바로 Brigadier이라는 새로운 명령 체계 시스템인데, Bukkit API는 망할 레거시 호환성을 지키겠다고 1.13 이전의 구식 명령 체계를 상위 버전에서 다시 구현해두었습니다.

이제 편하게 알록달록 명령어를 구현할 시간입니다.

<br>

## 새로운 방식 (Daydream Brigadier API 사용)

여기까지 뒤로가기를 누르지 않고 읽었다면 당신은 참 개발자입니다. 👍
