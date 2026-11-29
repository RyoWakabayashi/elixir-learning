# Livebook で Lynx と Lean による Elixir の証明を体験する

## はじめに

AtCoder や Advent of Code を解いていると、同じ問題に対して複数の解法を試したくなります

答えが同じになることを確認しつつ、処理量や実行時間を比較できると面白そうです

そのために調べていたのが、Elixir の関数の処理量をモデル化し、上限の証明を Lean で検査する [reduction_bounds](https://github.com/zacky1972/reduction_bounds) です

ただ、その前に「Lean で証明を検査するとはどういうことなのか」を理解しておきたくなりました

そこで、Elixir の小さな関数を変更しながら、Lynx と Lean を試せる Livebook のノートブックを作りました

本記事では、そのノートブックで次のことを試します

- 正しい実装の性質を証明する
- わざと実装を間違えて、証明が通らなくなることを確認する
- 入力条件を外してみる
- 確かめる性質を弱くすると、間違った実装でも証明が通ることを確認する

サンプルのリポジトリーはこちらです

[elixir-learning](https://github.com/RyoWakabayashi/elixir-learning)

使用するノートブックは `livebooks/reduction_bounds/lynx_intro.livemd` です

Livebook 自体の基本操作については、以前の記事も参照してください

[Livebook のはじめ方](https://qiita.com/RyoWakabayashi/items/dc82ad3ed866d58a8acf)

## 実行環境

今回は Lean を含めた専用の Docker 環境を使用します

| ソフトウェア | バージョン |
| --- | --- |
| Livebook | 0.19.10 |
| Elixir | 1.20.2 |
| Lean | 4.35.0 |
| Elan | 4.4.0 |

Lake は Lean のツールチェーンに同梱されています

Lynx と reduction_bounds についても、ノートブック内で使用するコミットを固定しています

### Livebook の起動

サンプルのリポジトリーを取得します

```bash
git clone https://github.com/RyoWakabayashi/elixir-learning.git
cd elixir-learning
```

既に取得済みの場合は、ノートブックと専用 Docker 設定を含む状態へ更新してください

次のコマンドで起動します

```bash
docker compose -f docker-compose.reduction_bounds.yml up --build
```

専用の `Dockerfile.reduction_bounds` に必要な環境が含まれているので、ホスト側に Lean をインストールする必要はありません

ログに表示される URL をブラウザで開き、`reduction_bounds/lynx_intro.livemd` を開いてください

Livebook の画面には 8080 番、表などの表示には 8081 番ポートを使用します

他の Livebook などが同じポートを使っている場合は、停止してから起動してください

### セットアップ

ノートブックの一番上にあるセットアップセルを実行します

このセルで Lynx、reduction_bounds、Kino などを取得します

初回は依存ライブラリの取得と Lean 側のビルドに時間がかかります

以降のセルは上から順に実行してください

## Lean と Lynx の役割

まず、今回登場する道具を整理します

| 道具 | 役割 |
| --- | --- |
| Elixir | 調べたい関数と、その関数に成り立ってほしい性質を書く |
| Lynx | Elixir の関数と性質を Lean で扱える形へ翻訳する |
| Lean | 与えられた性質について、証明を検査する |
| Lake | Lean 側のビルド、依存関係の管理、プログラムの起動を取りまとめる |
| Elan | Lean のバージョンをインストール、選択する |

Lake は、Elixir の Mix に近い役割です

ノートブックからは Lynx を呼び出し、Lynx が Lake を介して Lean 側の検査用プログラムを起動します

```text
Livebook の Elixir セル
  → Lynx に翻訳と検査を依頼
    → Lake を介して検査用プログラムを起動
      → Lean が証明を検査
  ← Livebook に結果を表示
```

Lean は数学の主張と証明をコードで書ける言語でもあります

今回は、Elixir で書いた関数について「どの入力で、何が成り立つのか」を確かめるために使います

[Lynx の説明はこちら](https://github.com/josevalim/lynx/blob/d74890ac7a446d57b762d0e4fcd3c848146b2ff6/README.md)

[Lake の説明はこちら](https://lean-lang.org/doc/reference/latest/Build-Tools-and-Distribution/Lake/)

## まずは普通に Elixir で動かす

1 を足す関数と、1 を引く関数を用意します

```elixir
defmodule LynxFirstSteps do
  def encode(x), do: x + 1
  def decode(x), do: x - 1
end

LynxFirstSteps.decode(LynxFirstSteps.encode(5))
```

実行結果は `5` です

```text
5 → 6 → 5
```

ノートブックでは、負の数や 0 も含めて実行結果を表にしています

| 入力 | 1 を足す | 1 を引く | 元に戻ったか |
| --- | --- | --- | --- |
| -3 | -2 | -3 | true |
| 0 | 1 | 0 | true |
| 5 | 6 | 5 | true |
| 100 | 101 | 100 | true |

ここで確認できたのは、表にある 4 個の入力です

今度は「どの整数でも元に戻る」という性質を考えます

## 成り立ってほしい性質を書く

Lynx の `law` で、入力条件と期待する性質を書きます

以下はノートブックにあるコードです

```elixir
correct_source = ~S'''
defmodule LynxIntroGood do
  @compile :debug_info
  use Lynx.Laws

  def encode(x), do: x + 1
  def decode(x), do: x - 1

  law roundtrip(x),
    requires: is_integer(x),
    expects: decode(encode(x)) === x,
    proof: ~LEAN"""
    cases x <;>
      simp_all [«roundtrip:requires/1», «roundtrip:ensures/1»,
        «encode/1», «decode/1», Erlang.erlang.«is_integer/1»,
        Erlang.erlang.«+/2», Erlang.erlang.«-/2», Erlang.erlang.«=:=/2»]
    """
end
'''

[{LynxIntroGood, good_beam}] = Code.compile_string(correct_source)
```

それぞれの指定は次の意味です

| 指定 | 意味 |
| --- | --- |
| `law roundtrip(x)` | この性質に roundtrip という名前を付ける |
| `requires: is_integer(x)` | x が整数の場合を対象にする |
| `expects: decode(encode(x)) === x` | 変換して戻すと、元の x と厳密に等しくなる |
| `proof: ~LEAN""" ... """` | その性質が成り立つ理由を Lean の文法で書く |

`requires` が前提、`expects` が示したい結論です

`proof` には、前提から結論へつながる証明手順を書きます

今回は「入力を値の種類ごとに場合分けし、整数なら足し算と引き算が打ち消し合うことを示す」という手順です

### expects と ensures の対応

証明の中にある `«roundtrip:ensures/1»` は、少し分かりにくい名前です

これは、`expects` に書いた式を本体に持つ、Lynx が自動生成する補助関数です

```text
law の名前：roundtrip
expects の式：decode(encode(x)) === x
    ↓
補助関数の名前：roundtrip:ensures
補助関数の本体：decode(encode(x)) === x
    ↓ Lean へ翻訳
«roundtrip:ensures/1»
```

`roundtrip` は law の名前、`:ensures` は Lynx が付ける接尾辞、`/1` は引数が 1 個という意味です

`«…»` は記号を含む名前を Lean で書くための囲みです

同様に、`requires` の式からは `«roundtrip:requires/1»` が作られます

[補助関数を生成している実装はこちら](https://github.com/josevalim/lynx/blob/d74890ac7a446d57b762d0e4fcd3c848146b2ff6/lib/lynx/laws.ex#L249-L289)

### proof の読み方

証明に使っている操作は、次のように読みます

| 記述 | 意味 |
| --- | --- |
| `cases x` | x を整数、アトムなどの種類ごとに場合分けする |
| `<;>` | 分かれたすべての場合に、次の操作を行う |
| `simp_all [...]` | 前提と結論を、既知の等式や指定した定義を使って整理する |

`[...]` に並べているのは、式を整理するときに使う定義などの名前です

整数の場合は、関数の定義を開くと `(x + 1) - 1 = x` という整数の等式に帰着します

整数以外の場合は、`requires: is_integer(x)` という前提と両立しないため、今回保証する対象から除外できます

タクティクと呼ばれるこれらの操作から証明が組み立てられ、Lean の中心部分であるカーネルがその証明を検査します

## Lean で証明を検査する

`Code.compile_string` の結果として保持した `good_beam` は、コンパイル済みのモジュールを表す BEAM バイナリです

Livebook 内で作ったこのモジュールを、次のように Lynx に渡します

```elixir
Mix.in_install_project(fn ->
  Lynx.Laws.verify([good_beam], cache: false)
end)
```

ノートブックでは、この呼び出しに進捗表示や診断の表示を加えています

返された検査レポートがすべて `:ok` なら、証明が受理されています

今回の成功は「翻訳されたプログラムについて、整数という条件を満たすすべての入力で、元に戻る性質の証明が通った」という意味です

大量の整数を順番に実行し切ったわけではありません

また、ノートブックでは Lynx が実際に生成した Lean のソースも表示します

元の Elixir、翻訳された関数、証明する主張をタブで見比べられます

## わざと実装を間違えてみる

`decode` を、2 を引く実装に変えます

```elixir
def decode(x), do: x - 2
```

`requires`、`expects`、`proof` はそのままにします

入力 5 の実行結果は、次のようになります

```text
5 → 6 → 4
```

元に戻っていません

この実装では、証明も受理されなくなります

### Lean の診断を読む

「Leanの診断」のタブを開くと、次の表示を確認できます

```text
unsolved goals
case integer
a✝ : Int
⊢ a✝ + 1 - 2 = a✝
```

`unsolved goals` は「証明すべきことが残っている」という意味です

| 表示 | 読み方 |
| --- | --- |
| `unsolved goals` | 今回の証明手順では、証明が完成しなかった |
| `case integer` | 整数の場合を調べている |
| `a✝ : Int` | a✝ という名前の任意の整数を考えている |
| `⊢ a✝ + 1 - 2 = a✝` | この等式を示す必要があるが、まだ示せていない |

`⊢` の右側が、証明すべき結論です

`a✝` は場合分けで整数値に付けられた名前で、フォームに入力した 5 に固定されているわけではありません

この式の左辺は `a✝ - 1` なので、元の `a✝` と一致しません

[Lean の証明状態の読み方はこちら](https://lean-lang.org/doc/reference/latest/Tactic-Proofs/Reading-Proof-States/)

### Elixir の実行結果と区別する

実行結果の表には、次のエラーも表示されます

```text
RuntimeError: law roundtrip/1 expects returned false
```

こちらは「Elixir として入力 5 で実行したら、`expects` の判定が false になった」という意味です

| 確認方法 | 今回分かったこと |
| --- | --- |
| Lean による証明の検査 | 証明すべき目標が残り、この証明は受理されなかった |
| 入力 5 での実行 | 結果が 4 になり、元に戻らない具体例が見つかった |

一般には、証明が通らない原因が、証明手順の不足である可能性もあります

今回は入力 5 という反例もあるので、主張自体が成り立たないことが分かります

なお、結果欄の「この例では想定どおり」は、教材として、わざと証明が通らない実装を用意しているという意味です

実験室で自分が選んだ予想とは別なので、予想と食い違う表示が同時に出ることもあります

## 入力条件を外してみる

実装を正しいものに戻し、入力条件を変更します

```elixir
requires: true
```

これで整数以外の値も対象になります

入力が 5 なら正常に元に戻りますが、`:hello` に 1 を足そうとすると `ArithmeticError` になります

「どのような値でも正常に元に戻る」という主張は成り立たず、同じ証明も通りません

何を入力条件にするかも、仕様の一部です

## 確かめる性質を弱くしてみる

今度は 2 を引く実装にし、入力条件を `requires: is_integer(x)` に戻したうえで、`expects` を変更します

```elixir
expects: is_integer(decode(encode(x)))
```

元に戻ることを求めず、整数が返ることだけを求めています

この場合、証明は受理されます

入力 5 の結果が 4 でも、4 は整数なので、書いた性質を満たしているからです

| 入力 | 実行結果 | 元に戻ったか | 整数が返ったか |
| --- | --- | --- | --- |
| 5 | 4 | false | true |

証明が通ったときには、何を証明したのかも確認する必要があります

「整数が返る」ことを証明しても、「元に戻る」ことまで保証したわけではありません

## 結果を予想して試す

ノートブックの 7 章には、例と入力を選んで試せる実験室を用意しています

「試す例」「手元で試す整数x」「Leanの結果を予想」を選び、「予想して検査する」を押してください

その都度 Lynx と Lean を呼び出して、証明の検査結果を表示します

4 つの例は、次の違いがあります

| 例 | 実装 | 入力条件 | 確かめる性質 | 証明 |
| --- | --- | --- | --- | --- |
| ① | 1 を足して 1 を引く | 整数 | 元に戻る | 受理される |
| ② | 1 を足して 2 を引く | 整数 | 元に戻る | 受理されない |
| ③ | 1 を足して 1 を引く | 条件なし | 元に戻る | 受理されない |
| ④ | 1 を足して 2 を引く | 整数 | 整数が返る | 受理される |

② と ④ を同じ入力で比べると、実装が同じでも、確かめる性質によって結果が変わることが分かります

フォームの入力を -7 などへ変えてみるのも面白いです

この入力欄で変わるのは、Elixir として手元で試す値です

Lean が検査する主張の範囲は、選択した例の `requires` で決まります

## 証明が実用で役立つ場面

今回の例は小さいですが、複雑な処理でも同じように「入力条件のもとで、必要な性質が保たれるか」を考えます

たとえば、単純なリスト走査を使う実装から、頻度表を使う高速な実装に書き換える場合です

定めた条件を満たすすべての入力について、変更前後の答えが一致することを証明できれば、結果を保って高速化する根拠になります

変換して戻す処理なら、保存・復元やエンコード・デコードでデータが欠けないことを調べられます

証明の検査を CI に組み込めば、コード変更後に、それまで通っていた証明が通らなくなったことにも気付けます

実際の利用例として、AWS は認可言語 Cedar のモデルを Lean で作り、「禁止条件を満たす要求は、許可条件も満たしていても拒否する」といった性質を証明しています

本番の Rust 実装については、そのモデルとの比較テストも行っています

[AWS による解説はこちら](https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development/)

Lynx では、翻訳とランタイムモデルが適切であることを前提に、翻訳されたプログラムの性質を検査します

使用中の版は実験的な段階で、対応するコードに制限もあるため、このノートブックでは整数の加減算という小さな例を扱っています

## 次は処理量の上限へ

同じディレクトリーには、`complexity_comparison.livemd` という計算量比較ノートブックも用意しています

AtCoder と Advent of Code の解法について、主要操作の回数、BEAM の reductions 数、実行時間をグラフで比較します

さらに、対応する関数について reduction_bounds が求めた、モデル上の処理量の上限も表示します

たとえばリストの走査なら、次のような式を扱います

```text
処理量 ≤ E + m × S

m：リストの要素数の上限
E：終了するときのコスト
S：1 要素分を処理するコストの上限
```

ここでは「元に戻る」の代わりに、「処理量がこの式以下になる」という性質の証明を検査します

この上限の単位は、操作にコストを割り当てたモデル上の単位です

そのまま実際のミリ秒や BEAM の reductions 数の上限になるわけではありません

また、現在の計算量比較ノートブックで Lean が確認しているのは、一部の関数についてのモデル上の上限などです

AoC の二つの解法全体が常に同じ答えになることや、AtCoder の解法全体の計算量まで証明しているわけではありません

## まとめ

Lynx と Lean を Livebook から動かし、実装、入力条件、確かめる性質を変えてみました

特に、同じ実装でも「元に戻る」を求めるか「整数が返る」だけを求めるかで、証明の結果が変わるのが面白いところです

実行結果の表と Lean の診断を見比べながら、何を保証したいのかを考えてみてください
