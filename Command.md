# What
コマンド実装を容易にする機能です。<br/>

## 主要なコンポーネント
`CommandObject`: コマンドの基本構造を定義するインターフェース </br>
`StructuredCommandBuilder`: CommandObjectを構築するビルダークラス </br>
`ArgumentExecutorNode`: コマンドの実行ロジックを定義する抽象クラス </br>
`ArgumentBranchNode`: コマンドの分岐を定義するクラス </br>
`StructuredCommandRegistry`: CommandObjectをゲームサーバーに登録するクラス </br>