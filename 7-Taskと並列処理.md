## 7-1. Task.async と Task.await

バックグラウンド(のプロセス)で、処理を走らせたいときは、[Taskモジュール](https://hexdocs.pm/elixir/Task.html)を利用します。

``Task.async(実行させたい関数のモジュール, 関数名, 引数)``とすれば、引数の関数を実行する独立したプロセスが起動し、そのプロセスのIDと参照(これをタスクディスクリプタと言います)が返されます。

``Task.async``の結果を取得するには、``Task.await(タスクディスクリプタ)``とすることで取得できます。

## 7-2. sleep_randのバックグラウンド処理

``sleep_rand(1000)``をバックグラウンドで実行させるには、``Task``を使って、モジュールを``Lesson``、関数名を``:sleep_rand``、引数を``[1000]``として以下の様に処理を行います。``d``はタスクディスクリプタです。

```
$ iex -S mix
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Compiling 1 file (.ex)
Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> d = Task.async(Lesson, :sleep_rand, [1000])
%Task{
  owner: #PID<0.145.0>,
  pid: #PID<0.147.0>,
  ref: #Reference<0.1889847915.1488977922.160408>
}
iex(2)> Task.await(d)
329
iex(3)>
```

## 7-3. 並列に実行

複数の``sleep_rand(1000)``を並列に実行するには、以下の様に処理します。

(1) ``sleep_rand(1000)``を実行するタスクディスクリプタのリストを作成する

(2) (1)のタスクディスクリプタのリストのそれぞれの要素に対して、``Task.await``を適用して結果のリストを取得する

### (1) タスクディスクリプタのリスト

10個のタスクディスクリプタのリストは以下の様に生成できます

```
$ iex -S mix
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Compiling 1 file (.ex)
Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)

iex(1)> list = Enum.map(1..10, fn(_) -> Task.async(Lesson, :sleep_rand, [1000]) end)
[
  %Task{
    owner: #PID<0.145.0>,
    pid: #PID<0.150.0>,
    ref: #Reference<0.1889847915.1488977924.159955>
  },
  〜略〜
  %Task{
    owner: #PID<0.145.0>,
    pid: #PID<0.159.0>,
    ref: #Reference<0.1889847915.1488977923.159440>
  }
]
iex(2)>
```

### (2) Task.awaitの適用

(1)のリスト``list``のそれぞれの要素(タスクディスクリプタ)に対して、``Task.await``を適用すると、

```
iex(2)> Enum.map(list, fn(d) -> Task.await(d) end)
[195, 830, 941, 69, 433, 207, 897, 778, 169, 118]
iex(3)
```

となり、``sleep_rand(1000)``を10回実行した結果が得られます。

## 7-4. n回、sleep_randを並列実行する

任意の回数だけ``sleep_rand(1000)``を並列実行する関数を``exec_pal``として[lib/lesson.ex](https://github.com/ohr486/ErlangElixirFestHandsOn2019/blob/master/lesson/lib/lesson.ex)に実装すると以下の様になります。

```
  # 7-4
  # n回、sleep_rand(1000)を並列に実行する
  def exec_pal(n) do
    IO.puts "=== 開始: #{n}回rand_sleepを繰り返す(並列) ==="
    list = Enum.map(1..n, fn(_) -> Task.async(Lesson, :sleep_rand, [1000]) end)
    result = Enum.map(list, fn(d) -> Task.await(d) end)
    IO.puts "=== 終了: #{n}回rand_sleepを繰り返す(並列) ==="
    result
  end
```