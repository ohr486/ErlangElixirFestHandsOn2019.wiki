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

## 7-3. 並行に実行

複数の``sleep_rand(1000)``を並行に実行するには、以下の様に処理します。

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

## 7-4. n回、sleep_randを並行実行する

任意の回数だけ``sleep_rand(1000)``を並行実行する関数を``exec_pal``として[lib/lesson.ex](https://github.com/ohr486/ErlangElixirFestHandsOn2019/blob/master/lesson/lib/lesson.ex)に実装すると以下の様になります。

```
  # 7-4
  # n回、sleep_rand(1000)を並行に実行する
  def exec_pal(n) do
    IO.puts "=== 開始: #{n}回rand_sleepを繰り返す(並行) ==="
    list = Enum.map(1..n, fn(_) -> Task.async(Lesson, :sleep_rand, [1000]) end)
    result = Enum.map(list, fn(d) -> Task.await(d) end)
    IO.puts "=== 終了: #{n}回rand_sleepを繰り返す(並行) ==="
    result
  end
```

10回、100回、1000回の実行結果は以下となります。

```
$ iex -S mix
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> Lesson.exec_pal(10)
=== 開始: 10回rand_sleepを繰り返す(並行) ===
=== 終了: 10回rand_sleepを繰り返す(並行) ===
[122, 431, 638, 430, 802, 929, 484, 849, 83, 497]
iex(2)> Lesson.exec_pal(100)
=== 開始: 100回rand_sleepを繰り返す(並行) ===
=== 終了: 100回rand_sleepを繰り返す(並行) ===
[223, 170, 833, 336, 95, 871, 911, 154, 108, 329, 974, 37, 683, 142, 568, 611,
 362, 652, 225, 636, 476, 584, 824, 593, 83, 30, 49, 140, 395, 483, 556, 575,
 885, 739, 815, 378, 371, 550, 267, 247, 941, 605, 935, 565, 227, 828, 873, 687,
 610, 542, ...]
iex(3)> Lesson.exec_pal(1000)
=== 開始: 1000回rand_sleepを繰り返す(並行) ===
=== 終了: 1000回rand_sleepを繰り返す(並行) ===
[235, 778, 129, 156, 168, 585, 993, 191, 837, 602, 678, 393, 621, 189, 249, 479,
 158, 562, 960, 768, 760, 344, 178, 193, 806, 735, 724, 324, 920, 778, 128, 971,
 148, 780, 393, 283, 3, 115, 846, 392, 631, 719, 330, 338, 426, 363, 894, 728,
 229, 532, ...]
iex(4)>
```