---
title: "テストコードで学ぶ送金の基本 | Bitcoin"
slug: "bitcoin-test-wallet-basic"
date: 2026-12-30T15:00:00+09:00
draft: false
tags: ["暗号資産", "ビットコイン"]
cover:
  image: "images/bitcoin-test-wallet-basic-top.png"
  alt: "顔のある水たまりのようなmempoolを、大きな丸いキャラクターがのぞき込んでいるイラスト"
---

暗号資産（仮想通貨）の仕組みや挙動を詳しく知りたいなと思ったとき、プログラムのコードを追っかけて解読するのはけっこう（かなり）大変です。が、**テストコード**なら少し難易度が下がります。

テストコードには、「こう動くはず」という期待値とその準備が１つのファイルにまとまっていて、比較的読みやすいです。

またテストにはテストファイル名・テスト名から何を期待しているか分かるものも多いです。なので、テスト群を逆引き辞典のように使って、知りたい動きが名前に入っているテストを引けば「そのコインの正しい動き」を知ることができます。

今回は暗号資産の基本である、**送金**をビットコインのテストコードから勉強します。

コードはこちらからお借りしています（2026年12月27日時点のもの）：[`wallet_basic.py`](https://github.com/bitcoin/bitcoin/blob/9d9b97e/test/functional/wallet_basic.py)

## テストコードを読む前に

このテストに頻出する関数や、テストのアサーションは以下のようなものがあります。

- `self.generate(ノード, 個数)`：指定したノードでブロックを掘る
- `self.対象ノード.gettxout()`：対象ノードから、指定した粒1個の情報をゲット
- `self.対象ノード.getbalance()`：対象ノードのウォレット残高をゲット（使用可能な残高のみ）
- `self.対象ノード.listunspent()`：対象ノードのウォレットにある粒の一覧（使用可能な粒のみ）
- `assert_equal(A, B)`：AとBが同じであることを期待

また、テストコードには説明が書かれていない前提として、以下があります。

- 3台のノードをまっさらな状態から起動し、それぞれのノードの操作とコインの粒の挙動をチェックするというシナリオ
- ビットコインのブロック報酬は50BTC（初期値）
- ブロック報酬が使えるようになるまでには100ブロック待ちが必要

## 1. 【ノード0】が1ブロック掘る

まず、3台起動しているうちの「ノード0」が1ブロック掘ります。そのあと、ノード0の残高をチェックしています。

```python
self.generate(self.nodes[0], 1, sync_fun=self.no_op)

balances = self.nodes[0].getbalances()
assert_equal(balances["mine"]["immature"], 50)
assert_equal(balances["mine"]["trusted"], 0)
```

balancesから、2つのことをチェックしています。

- `immature`なコインが50であること（未成熟だからまだ使えない）
- `trusted`なコインは0であること（使用可能な残高はまだない）

ブロック報酬の50はすべて`immature`となっています。期待通り、掘った報酬は帳簿には載るけれど、まだ使えない状態です。

{{< tips >}}
残高を管理しているのはノードではなく、ノードの中にあるウォレットです。ビットコインのノードのソフトはウォレットの機能を内蔵していて、このテストでは1台が「ノード」「掘る人」「ウォレット」の3役を兼ねているようです。
{{< /tips >}}

## 2. 【ノード1】が、101ブロックを掘る

次に、まだ何も掘っていない「ノード1」が101ブロック掘ります。

```python
self.generate(self.nodes[1], COINBASE_MATURITY + 1)

assert_equal(self.nodes[0].getbalance(), 50)
assert_equal(self.nodes[1].getbalance(), 50)
assert_equal(self.nodes[2].getbalance(), 0)
```

`COINBASE_MATURITY`には**100**という数が入っています。なので、`100`+`1`で**101ブロック掘る**、という指示になっています。

そして100は、ビットコインにおけるブロック報酬が使えるようになるまでの待ち期間を指します。ということは、ノード0が最初に掘った1ブロックと合わせると、以下のようになっているはずです。

| 報酬 | その時点のブロック高 | 状態 |
|---|---|---|
| ノード0が掘った1ブロック | 1 | 上に101個積まれたので、使える |
| ノード1が掘った最初の1個 | 2 | 上に100個積まれたので、使える |
| ノード1が掘った残り100個 | 3〜102 | まだ使えない |

このことを、3行の`assert_equal`で検証しています。ノード0の残高は50、ノード1も50（100個分の報酬はまだ使えない）。ノード2はまだ掘ってないので0のままです。

{{< tips >}}
100ブロックもの待ちは何かというと、ブロックはあとから別の枝に負けて、無かったことになる場合があるからです。そうなると報酬も消えます。消えるかもしれないコインで支払いをされると困るので、上に100個積まれるまで使わせない、ということのようです。
{{< /tips >}}

## 3. UTXO（粒）のチェック

続いて、UTXO（まだ使っていないコインの粒）の確認です。コードにあるコメント「Check that only first and second nodes have UTXOs」の通り、ノード0とノード1のみが粒を持っていることをチェックしています。

```python
# Check that only first and second nodes have UTXOs
utxos = self.nodes[0].listunspent()
assert_equal(len(utxos), 1)
assert_equal(len(self.nodes[1].listunspent()), 1)
assert_equal(len(self.nodes[2].listunspent()), 0)
```

ノード0・ノード1、両方1粒ずつ持っています。

ちなみに、「ノード1は101回報酬をもらったのだから粒も101個あるはずでは？」と思うかもしれませんが、`listunspent()`は**いま使える粒を対象**とする関数でした。つまり成熟していない報酬の粒は対象外となっています。

## 4. 送金を2回行う

いよいよ送金です。ノード0からノード2へ、2回送ります。

```python
self.nodes[0].sendtoaddress(self.nodes[2].getnewaddress(), 11)
mempool_txid = self.nodes[0].sendtoaddress(self.nodes[2].getnewaddress(), 10)
```

「ノード2」に新しい受取アドレスを作る +「ノード0」からそこへ送金、を2回行っています。それぞれ11BTC、10BTCの送金です。

- ノード0：50BTCの粒1つを所有
- ノード0からノード2へ：1回目の送金11BTC（自分宛てのお釣り約39BTC）
- ノード0からノード2へ：2回目の送金10BTC（自分宛てのお釣り約29BTC）

こういう流れになりますが、この間にブロックは掘られていません。つまり1回目の送金はまだ確定していません。でも、2回目も続けて送金手続きが行えます。

2回目の送金は、**まだブロックに入っていない1回目のお釣り**を材料にしています。自分で作った取引のお釣りは、自分が二重に使わない限り消えないので、ウォレットは先に残高としてカウントしていて、続けて使えるのだそうです。

2回目の送金で取得したトランザクションIDは、`mempool_txid`という変数に入れています。このあとの検証で使うためです。
<!-- お釣りは誰かから返してもらうものではなく、送金の取引の中に「自分あての粒」として最初から書き込まれている、というのも今回知りました。 -->

## 5. 送金手続きから確定の間にあるメモリプール

送金した直後、まだブロックに入っていない状態の検証に移ります。

ここで出てくる**mempool**とはメモリプールの略称のようなもので、**まだブロックに入っていない取引を置いておく場所**です。ノードごとに1つずつ持っています。

mempoolは、粒そのものではなく「この粒を使います」と書かれた取引情報を一時的に保持する役割です。なので、チェーンの情報は何も書き換えません（ウォレットの残高は、送った時点で減ります）。

ここで使われている関数`gettxout()`は、第3引数でmempoolを含めるかどうかのスイッチができます。「含める」の場合、「**mempoolにある取引を、もう実行されたものとして答える**」という扱いになります。それを踏まえた検証コードは以下です（日本語のコメントは私が足したものです）。

```python
txout = self.nodes[0].gettxout(confirmed_txid, confirmed_index, False) # mempoolは含めない
assert_equal(txout['value'], 50)
txout = self.nodes[0].gettxout(confirmed_txid, confirmed_index)  # 第3引数なしならデフォルトでmempoolを含める
assert txout is None
txout = self.nodes[0].gettxout(confirmed_txid, confirmed_index, True) # mempoolを含める
assert txout is None
```

ここで見ている粒は、ノード0が最初に掘った報酬の50BTCの粒です。

- 1つめの検証：（mempoolは含めない = 確定した分だけを見る）元の粒はまだある・粒の額は50
- 2つめの検証：（省略するとデフォルトの挙動 = mempoolの取引を、実行済みと仮定して見る）元の粒はもう無い
- 3つめの検証：（mempoolを含める = mempoolの取引を、実行済みと仮定して見る）元の粒はもう無い

## 6. メモリプールの粒も検証

先ほど`mempool_txid`に保存した**2回目の取引ID**を使って、もう1つ検証しています。

テストコードにあるコメントを先に要約しておきます。

- mempoolにある取引の新しい粒は、mempoolを含めなければ見えず、含めれば見える
- mempoolの取引の粒は、番号がランダムに割り当てられる。ただし、10はノード2へ、残りはノード0へ行く

```python
# new utxo from mempool should be invisible if you exclude mempool
# but visible if you include mempool
txout = self.nodes[0].gettxout(mempool_txid, 0, False)
assert txout is None
txout1 = self.nodes[0].gettxout(mempool_txid, 0, True)
txout2 = self.nodes[0].gettxout(mempool_txid, 1, True)
# note the mempool tx will have randomly assigned indices
# but 10 will go to node2 and the rest will go to node0
balance = self.nodes[0].getbalance()
assert_equal(set([txout1['value'], txout2['value']]), set([10, balance]))
assert_equal(self.nodes[0].getbalances()["mine"]["immature"], 0)
```

1行目では、粒の存在チェックをしています。こちらは先ほどとは逆です。新しい粒は取引の中に書かれていますが、その取引がまだブロックに入っていないので、mempoolを含めないと見えません。

その後で、2回目の取引情報を取得しています。`mempool_txid`に紐づいた情報は「ノード2あての10」と「お釣り」です。それぞれを、`txout1`・`txout2`という変数に取り出します。

そして、最後の2行でそれぞれの突き合わせをしています。

- `txout1`・`txout2`の値が、10・「ノード0の残高」と一致するか（順不同）
- ノード0の未成熟なコインが0か（100ブロック待ちが済んでいるので0のはず）

お釣りの額を「ノード0の残高」と比べているのは、ノード0がいま持っている粒が2回目のお釣り1個だけなので、残高がそのままお釣りの額になるからです。

{{< tips >}}
（順不同）と書いた突き合わせの箇所ですが、これは「ノード2あての10」と「お釣り」の情報が何番目に入っているかが分からないからです。どちらが0番でどちらが1番かは毎回変わります。そのためテストは、順番を問わない比べ方（`set`）を使っています。
{{< /tips >}}

## 7. ブロックに入れる

最後に、ノード0が1ブロック掘ります。ここで2回の送金（11BTCと10BTC）がブロックに入ります。

```python
# Have node0 mine a block, thus it will collect its own fee.
self.generate(self.nodes[0], 1)
```

コメントには「ノード0に掘らせるので、自分が払った手数料を自分で回収する」とあります。手数料は掘った人の報酬に上乗せされるので、送った本人が掘れば手元に戻ります。

## ここまでが基本の送金テスト

このファイルのテストコードはこのあとも続きますが、この後からはロック関連に検証内容が変わるのでこの記事ではここまでとします。

次は、二重支払いのテストを読んでみたいと思います。
