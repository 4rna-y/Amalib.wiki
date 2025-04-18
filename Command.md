# What
コマンド実装を容易にする機能です。<br/>
`StructuredCommandBuilder`クラスで`CommandObject`クラスのインスタンスを生成することで**引数で処理が分岐するコマンドを簡単に作成することができる**。<br/>
`StructuredCommandRegistry`オブジェクトで`CommandObject`クラスのインスタンスを登録することで**Pluginにコマンドが登録され、Tab補完が自動で実装される**。<br/>
従来の方法であれば下記の記述をしなければならないが、この機能はこの記述を省略することができる。
```kotlin:ExampleCommandExecutor.kt
class ExampleCommandExecutor : TabExecutor
{
    override fun onCommand(sender: CommandSender, command: Command, label: String, args: Array<out String>): Boolean
    {
        // なんらかの処理...
        return true
    }

    override fun onTabComplete(sender: CommandSender, command: Command, label: String, args: Array<out String>): MutableList<String>
    {
        // Tab補完の処理...
        return mutableListOf()
    }
}
```

# How
プラグインの`onEnable()`メソッドなどで、下記の記述をすることでコマンドを登録することができる。
```kotlin:YourPlugin.kt
override fun onEnable()
{
    Amalib.initialize(this) // 必ず実行してください

    val cmd = StructuredCommandBuilder("game", provider)
        .add<StartArgumentExecutor>()
        .build()

    StructuredCommandRegistry.register(cmd)
}
```
```kotlin:StartArgumentExecutor.kt
class StartArgumentExecutor : ArgumentExecutorNode("start")
{
    override fun execute(
        sender: CommandSender,
        args: Array<out String>
    ): Boolean
    {
        sender.sendMessage("Hello from /game start")
        return true
    }
}
```

