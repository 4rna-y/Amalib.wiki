# 概要
コマンド実装を容易にする機能です。<br/>
この機能はプラグインフレームワークから提供されているコマンドシステムのラッパーであり、コマンド引数による分岐処理を記述することなく構築できます。

## 主要なコンポーネント
* `CommandObject` <br>
コマンドの基本構造を定義するインターフェース <br>
* `StructuredCommandBuilder` <br>
CommandObjectを構築するビルダークラス <br>
* `ArgumentExecutorNode` <br>
コマンドの実行ロジックを定義する抽象クラス <br>
* `ArgumentBranchNode` <br>
コマンドの分岐を定義するクラス <br>
* `StructuredCommandRegistry` <br>
CommandObjectをゲームサーバーに登録するクラス <br>

# 使用例
## 実行ロジックを定義する
```kotlin:ShowArgumentNode.kt
class ShowArgumentNode : ArgumentExecutorNode("show")
{
    override fun execute(sender: CommandSender, args: Array<out String>): Boolean
    {
        sender.sendMessage("called show")
        return true
    }
}
```

## `CommandObject`を作成し登録する
```kotlin:YourPlugin.kt
override fun onEnable()
{
    // StructuredCommandRegistryを登録する
    val provider = ServiceCollection(this)
        .useStructuredCommand()
        .build()
    
    // コマンドを構築する
    val commandObject = StructuredCommandBuilder("game", provider)
        .add("config") // 分岐
        {
            it.add<ShowArgumentNode>()
        }
        .build()

    // コマンドを登録する
    provider.getStructuredCommandRegistry().register(commandObject)
}
```

# 依存性の注入
`ArgumentExecutorNode`においてオブジェクトを注入することができます。
```kt:YourPlugin.kt
override fun onEnable()
{
    // ConfigServiceを登録する
    val provider = ServiceCollection(this)
        .useStructuredCommand()
        .addSingleton<ConfigService, ConfigServiceImpl>()
        .build()
    
    val commandObject = StructuredCommandBuilder("game", provider)
        .add("config")
        {
            it.add<ShowArgumentNode>()
        }
        .build()

    provider.getStructuredCommandRegistry().register(commandObject)
}
```

```kotlin:ShowArgumentNode.kt
class ShowArgumentNode(
    private val configService: ConfigService // コンストラクタに登録したインターフェースを宣言する
) : ArgumentExecutorNode("show")
{
    override fun execute(sender: CommandSender, args: Array<out String>): Boolean
    {
        sender.sendMessage(configService.getConfigMap())
        return true
    }
}
```