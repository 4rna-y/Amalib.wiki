# What
コマンド実装を容易にする機能です。<br/>

## 主要なコンポーネント
`CommandObject`: コマンドの基本構造を定義するインターフェース
`StructuredCommandBuilder`: CommandObjectを構築するビルダークラス
`ArgumentExecutorNode`: コマンドの実行ロジックを定義する抽象クラス
`ArgumentBranchNode`: コマンドの分岐を定義するクラス 
`StructuredCommandRegistry`: CommandObjectをゲームサーバーに登録するクラス 