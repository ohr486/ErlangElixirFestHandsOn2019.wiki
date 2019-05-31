## 2-1. elixirのプロジェクト

elixirはプロジェクトという単位でプログラム・アプリを管理します。 プロジェクトの作成・実行・管理を行う為、elixirはmixという便利なツールを提供します。

### mix

mixはelixirのタスクランナー、プロジェクト管理を行うツールです。 Rubyを知っている人は、rakeとgemとbundlerを合わせたようなものだと思うと理解しやすいかもしれません。

mixでできることは、``mix help``で確認することができます。

```
# mix help
mix                   # Runs the default task (current: "mix run")
mix app.start         # Starts all registered apps
mix app.tree          # Prints the application tree
mix archive           # Lists installed archives
mix archive.build     # Archives this project into a .ez file
mix archive.install   # Installs an archive locally
mix archive.uninstall # Uninstalls archives
〜略〜
#
```

### プロジェクトの作成

elixirのアプリをは、``mix new (プロジェクト名)`` を実行して作成します。

```
$ mix new myprj
* creating README.md
* creating .formatter.exs
* creating .gitignore
* creating mix.exs
* creating config
* creating config/config.exs
* creating lib
* creating lib/myprj.ex
* creating test
* creating test/test_helper.exs
* creating test/myprj_test.exs

Your Mix project was created successfully.
You can use "mix" to compile it, test it, and more:

    cd myprj
    mix test

Run "mix help" for more commands.
$
```

## 2-2. elixirプロジェクトのディレクトリ構造

mixで作成したプロジェクトのディレクトリ構造は以下の通りです。

| ディレクトリ | 内容 |
| ---------- | --- |
| mix.exs    | プロジェクトのメタ情報 |
| config     | プロジェクトの設定ファイル |
| lib        | アプリの実体、ここにプログラムを実装 |
| test       | アプリのテストコード |
| deps       | 後述する依存ライブラリファイルのダウンロード先 |
| _build     | コンパイルされたバイナリファイルの保存先 |

## 2-3. 依存ライブラリの取得・ロード

elixirアプリは、アプリの実行に必要な依存ライブラリを以下の手順で取得することができます。

* プロジェクト直下の``mix.exs``ファイルに必要な依存ライブラリを指定
* ``mix deps.get``でライブラリをダウンロード
* ``iex -S mix``でライブラリをロードした状態でREPLを起動

## 2-4. ハンズオンプロジェクトの作成

それでは、lessonという名前で、ハンズオンで作成するプロジェクトを作成してください。

```
$ mix new lesson
* creating README.md
* creating .formatter.exs
* creating .gitignore
* creating mix.exs
* creating config
* creating config/config.exs
* creating lib
* creating lib/lesson.ex
* creating test
* creating test/test_helper.exs
* creating test/lesson_test.exs

Your Mix project was created successfully.
You can use "mix" to compile it, test it, and more:

    cd lesson
    mix test

Run "mix help" for more commands.
$
```

プロジェクトの設定をロードして起動するには、作成したプロジェクトのディレクトリに移動して``iex -S mix``とします。

```
$ cd lesson
$ iex -S mix
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Compiling 1 file (.ex)
Generated lesson app
Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)>
```