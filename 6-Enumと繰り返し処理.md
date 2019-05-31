## 6-1. Enum

繰り返し処理というと、``for``を思い浮かべるかもしれませんが、Elixirの繰り返し処理は、[Enumモジュール]()を使うケースが多いです。
``Enum.map``は、引数にリストとリストの各要素に適用する関数をとり、各リストの要素に関数を適用した結果をリストとして返します。

例えば、リスト``[1,2,3,4,5]``の各要素を2倍にする関数``func``を適用する場合は、``Enum.map([1,2,3,4,5], func)``として、結果は``[2,4,6,8,10]``となります。

## 6-2. 無名関数

前節の様に、Elixirは関数を値として利用することができます。

``fn(引数) -> 実行したい処理 end``とすることで、関数を表現できます。例えば、引数を２倍する関数を表すと、``fn(x) -> 2 * x end``となります。
前節の例の``func``にこの無名関数を適用すると以下の様になります。

```
$ iex
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> Enum.map([1,2,3,4,5], fn(x) -> 2 * x end)
[2, 4, 6, 8, 10]
iex(2)>
```

## 6-3. sleep_randの繰り返し処理

お題「(2) sleep_rand(1000)の処理を10回実行する」を考えてみます。

10回の繰り返し処理をEnumで表現すると、``Enum.(10個の要素を持つリスト, sleep_rand(1000)の処理を行う無名関数)``とすれば、sleepした時間の数字のリストを返すことができます。

Elixirで1から10までのリストを表現する際、``1 .. 10``とする事で1から10までのリスト``[1,2,3,4,5,6,7,8,9,10]``の意味になります。

``sleep_randの処理を行う無名関数``は、任意の引数をとって``sleep_rand``を実行するように、``fn(_) -> Lesson.sleep_rand(1000) end``と記載できます。

これらを組み合わせて、以下の様に``sleep_rand(1000)``を10回繰り返す処理を実行できます。

```
$ iex -S mix
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> Enum.map(1..10, fn(_) -> Lesson.sleep_rand(1000) end)
[743, 180, 649, 869, 990, 147, 720, 353, 324, 69]
iex(2)> Enum.map(1..10, fn(_) -> Lesson.sleep_rand(1000) end)
[233, 474, 368, 626, 66, 347, 778, 269, 625, 412]
iex(3)> Enum.map(1..10, fn(_) -> Lesson.sleep_rand(1000) end)
[38, 862, 301, 257, 896, 921, 139, 944, 572, 557]
iex(4)>
```

## 6-4. n回sleep_randを繰り返す

任意の回数だけ``sleep_rand(1000)``を繰り返す関数を``exec_seq``として[lib/lesson.ex](https://github.com/ohr486/ErlangElixirFestHandsOn2019/blob/master/lesson/lib/lesson.ex)に実装すると以下の様になります。

```
  # 6-4
  # n回、sleep_rand(1000)を繰り返す
  def exec_seq(n) do
    IO.puts "=== 開始: #{n}回rand_sleepを繰り返す ==="
    result = Enum.map(1 .. n, fn(_) -> sleep_rand(1000) end)
    IO.puts "=== 終了: #{n}回rand_sleepを繰り返す ==="
    result
  end
```

10回、100回の実行結果は以下の様になります。

```
$ iex -S mix
Erlang/OTP 22 [erts-10.4] [source] [64-bit] [smp:4:4] [ds:4:4:10] [async-threads:1] [hipe]

Interactive Elixir (1.8.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> Lesson.exec_seq(10)
=== 開始: 10回rand_sleepを繰り返す ===
=== 終了: 10回rand_sleepを繰り返す ===
[148, 299, 365, 553, 37, 164, 172, 596, 655, 805]
iex(2)> Lesson.exec_seq(100)
=== 開始: 100回rand_sleepを繰り返す ===
=== 終了: 100回rand_sleepを繰り返す ===
[419, 26, 321, 369, 47, 345, 95, 319, 296, 119, 515, 265, 728, 121, 929, 354,
 79, 905, 364, 553, 290, 212, 853, 516, 872, 564, 500, 793, 808, 395, 731, 260,
 93, 904, 770, 919, 590, 545, 368, 138, 153, 15, 52, 252, 301, 718, 707, 477,
 63, 895, ...]
iex(3)>
```