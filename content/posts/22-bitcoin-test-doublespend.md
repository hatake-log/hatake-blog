---
title: "テストコードで学ぶ二重支払い | Bitcoin"
slug: "bitcoin-test-doublespend"
date: 2027-01-02T09:00:00+09:00
draft: false
tags: ["暗号資産", "ビットコイン"]
cover:
  image: "images/bitcoin-test-wallet-basic-top.png"
  alt: "顔のある水たまりのようなmempoolを、大きな丸いキャラクターがのぞき込んでいるイラスト"
---

暗号資産（仮想通貨）の仕組みを知るために、ビットコインのテストコードを読むシリーズの2回目です。[前回：送金の基本](/posts/bitcoin-test-wallet-basic/)

今回は**二重支払い**です。同じコインを使った送金が重複したらどうなるか、を確かめているこちらのファイルを読みます。[`wallet_txn_doublespend.py`](https://github.com/bitcoin/bitcoin/blob/3fd68a9/test/functional/wallet_txn_doublespend.py)

## 二重支払いが起きるとき

UTXO（まだ使っていないコインの粒）を使った取引は、同じ粒を使うものでも、複数作成可能です。ただし、チェーンに入るのはそのうち1つだけです。

ここでは、同じ粒を使った取引が**ノード間でぶつかってしまった**、というシチュエーションで検証しています。

## テストコードを読む前に

今回のテストに繰り返し出てくる関数やアサーションは、以下のようなものです。

- `self.generate(ノード, 個数)`：指定したノードでブロックを掘る
- `self.対象ノード.getbalance()`：対象ノードのウォレット残高をゲット（使用可能な残高のみ）
- `self.対象ノード.getnewaddress()`：対象ノードのウォレットに、新しい受取アドレスを作る
- `self.対象ノード.gettransaction(取引ID)`：対象ノードのウォレットから、取引1件の情報をゲット（額・手数料・承認数など）
- `self.対象ノード.sendrawtransaction(署名済みの取引)`：取引を対象ノードに渡す
- `self.spend_utxo(粒, 宛先と額)`：粒を1つ名指しして送金する。このテストの中で作られた関数
- `assert_equal(A, B)`：AとBが同じであることを期待

## 3台のノードとその関係

今回のテストでも、3台のノードが登場します。そして、それぞれ最初から1,250BTCを持っている状態でテストが始まります。

ただ、一部の連携をわざと切っています。それが以下の箇所です。

```python
def setup_network(self):
    # Start with split network:
    super().setup_network()
    self.disconnect_nodes(1, 2)
```

これで「ノード0とノード1」「ノード2だけ」の2組に分かれます。組が違うと、取引もブロックも伝わりません。

## 1. 【ノード0】材料になる粒を2つ用意する

まずノード0が、**自分のアドレスあて**に1,219BTCと29BTCを送って、粒を2つ作ります。それぞれ`foo`と`bar`という名前で両者を区別しています。

```python
node0_address_foo = self.nodes[0].getnewaddress()
fund_foo_utxo = self.create_outpoints(self.nodes[0], outputs=[{node0_address_foo: 1219}])[0]
fund_foo_tx = self.nodes[0].gettransaction(fund_foo_utxo['txid'])
self.nodes[0].lockunspent(False, [fund_foo_utxo])

node0_address_bar = self.nodes[0].getnewaddress()
fund_bar_utxo = self.create_outpoints(node=self.nodes[0], outputs=[{node0_address_bar: 29}])[0]
fund_bar_tx = self.nodes[0].gettransaction(fund_bar_utxo['txid'])
```

4行目の`lockunspent()`は、粒にロックをかける関数です。この後続けて`bar`の粒を作るとき、ウォレットが材料として`foo`の粒を選んでしまうと困るので、先に印を付けているようです。
（第一引数が`False`ならロックする、という使い方のようです）

粒の準備ができたら、以下で初期状態を確認しています。

```python
assert_equal(self.nodes[0].getbalance(),
            starting_balance + fund_foo_tx["fee"] + fund_bar_tx["fee"])
```

`starting_balance`には設定した1,250が入っています。そこにfoo/barのトランザクション手数料（マイナス値）を足した値が今のノード0の残高となっています。

自分宛ての取引なので、残高から引かれるものは手数料のみ、ということですね。

## 2. 【ノード0からノード1】への取引を作成（取引A）

2つの粒、`fund_foo_utxo`・`fund_bar_utxo`を両方使って、「ノード1」へ1,240BTCを送るトランザクションを作ります。宛先の`node1_address`は、ノード1で作った受取アドレスです。

以下に色々と書いてありますが、7行目・8行目がその具体的な実行箇所です。

- 7行目：`createrawtransaction(inputs, outputs)`でトランザクションを作成
- 8行目：`signrawtransactionwithwallet(rawtx)`で、作成したトランザクションに署名

```python
doublespend_fee = Decimal('-.02')
inputs = [fund_foo_utxo, fund_bar_utxo]
change_address = self.nodes[0].getnewaddress()
outputs = {}
outputs[node1_address] = 1240
outputs[change_address] = 1248 - 1240 + doublespend_fee
rawtx = self.nodes[0].createrawtransaction(inputs, outputs)
doublespend = self.nodes[0].signrawtransactionwithwallet(rawtx)
assert_equal(doublespend["complete"], True)
```

最後の行で、署名が全部そろってトランザクションが完成したことを検証しています。あとでまたこの取引を使うので、ここではこれを**取引A**とします。

この時点で取引Aは完成していますが、**どのノードにも送っていません**。変数の中にあるだけです。

<!-- ### 手数料の決まり方

ビットコインの解説書などで、「手数料は入力の合計と合計と出力の合計の差」と説明されています。

どういうことかというと、「手数料」の値を明示的に指定するのではなく、支払いとお釣りの差額が**自動的に手数料と認識している**ということです。

先ほどのコードでは、ふだんウォレットが自動でやってくれる粒選び・お釣り・署名を、1つずつコードで実装していました。

ここで出てくる`change_address`は、ノード0で作った新しいアドレスです。ここにお釣りが返るように指定しています。

| 変数 | | 額 |
|---|---|---|
| `inputs` | 使う粒の合計（1,219 + 29） | 1,248 |
| `node1_address`にセット | ノード1あて | 1,240 |
| `change_address`宛 | 自分あてのお釣り | 7.98 |
| `doublespend_fee` | どこにも書かれていない残り = 手数料 | 0.02 |

6行目の式は、お釣りを「1,248 − 1,240 − 0.02 = 7.98」にするためのものでした。

裏を返すと、手で組み立てるときにお釣りを書き忘れると、残りが全部手数料になってしまいます。ふだんはウォレットが計算してくれるので意識しませんが、少し怖い仕組みです。 -->

## 3. 【ノード0からノード1】への取引を作成（取引B）

今度はまた「ノード1」に対して、同じ2つの粒を1つずつ使って40BTC・20BTCを送ります。こちらを**取引B**とします（2つのトランザクションですが、呼び方としてはBでまとめることとします）。

```python
# Create two spends using 1 50 BTC coin each
txid1 = self.spend_utxo(fund_foo_utxo, {node1_address: 40})
txid2 = self.spend_utxo(fund_bar_utxo, {node1_address: 20})

# Have node0 mine a block:
if (self.options.mine_block):
    self.generate(self.nodes[0], 1, sync_fun=lambda: self.sync_blocks(self.nodes[0:2]))
```

取引Aとは異なり、送金処理を**ネットワークに流します**。その後、ノード0が1ブロック掘ります。ノード0とノード1はつながっているので、このブロックはノード1にも届きます。

{{< tips >}}
ノード0がここで1ブロック掘るのは、テストを`--mineblock`というオプション付きで動かしたときだけです。テストコードは、掘る場合と掘らない場合の両方を検証できるようになっています。この記事では、掘る場合を読んでいきます。掘らない場合は、取引Bがブロックに入らない（承認数0）まま先へ進みますが、最後の結果は同じです。
{{< /tips >}}

このあとテストは、取引Bがブロックに入ったことを確かめています。

```python
if self.options.mine_block:
    assert_equal(tx1["confirmations"], 1)
    assert_equal(tx2["confirmations"], 1)
    # Node1's balance should be both transaction amounts:
    assert_equal(self.nodes[1].getbalance(), starting_balance - tx1["amount"] - tx2["amount"])
```

- 取引Bの2つの承認数が1であること（ブロックに入った）
- ノード1の残高が、1,250に40と20を足した1,310であること

`tx1["amount"]`は送った側のノード0から見た額なのでマイナスの値（−40）です。それを引いているので、結果として足し算になっています。

ここまでの状態はこうです。

| | ノード0と1 | ノード2 |
|---|---|---|
| 取引A（1,240） | ノード0が持っているだけ | 知らない |
| 取引B（40と20） | ブロックに入った（1承認） | 知らない |

<!-- 余談ですが、1行目のコメントは「50BTCの粒を1つずつ使う」と読めます。実際に使っているのは1,219と29の粒なので、昔の書き方のコメントが残っているようです。コメントは実行されないので、コードが変わっても置いていかれることがある、という見本でした。 -->

## 4. 【ノード2】に、取引Aを渡して掘らせる

ここで、分離されていた「ノード2」の出番です。ノード0で作って置いておいた「取引A（`doublespend`へ入れた）」を、ノード2に直接渡します。

```python
# Now give doublespend and its parents to miner:
self.nodes[2].sendrawtransaction(fund_foo_tx["hex"])
self.nodes[2].sendrawtransaction(fund_bar_tx["hex"])
doublespend_txid = self.nodes[2].sendrawtransaction(doublespend["hex"])
# ... mine a block...
self.generate(self.nodes[2], 1, sync_fun=self.no_op)
```

取引Aだけでなく、`foo`と`bar`の粒を作った取引（親の取引）も一緒に渡しています。ノード2は切り離されていたので、その2つの粒が存在することを知りません。粒を知らないと取引Aを受け取れないので、先に親の取引を渡す必要があるそうです。

ノード2は取引Bを知らないので、取引Aを問題なく受け取り、続けて**1ブロック掘ります**。

| | ノード0と1 | ノード2 |
|---|---|---|
| 知っている取引 | 取引B（40と20） | 取引A（1,240） |
| 掘ったブロック | 1個（取引B入り） | 1個（取引A入り） |

同じ粒を使う取引が、2つの組で別々にブロックに入りました。

## 5. つなぎ直すと、長いほうが勝つ

ここで切っていた接続を戻して、**ノード2がもう1ブロック掘ります**。

以下のコメントには「確実に同期させるために、もう1ブロック掘る」とあります。新しいブロックを流すことで、ノード0とノード1がノード2の枝（分岐したチェーン）を確実に受け取るようにしているようです。

```python
# Reconnect the split network, and sync chain:
self.connect_nodes(1, 2)
self.generate(self.nodes[2], 1)  # Mine another block to make sure we sync
assert_equal(self.nodes[0].gettransaction(doublespend_txid)["confirmations"], 2)
```

これで、ノード2の側のブロックは2個、ノード0と1の側は1個です。ノード0とノード1は長いほうに乗り換えます。自分たちが掘った1個（取引B入り）は捨てられます。

その結果、ノード0から見て**取引Aが2承認**になっています（上のコードの最後の行）。取引が入ったブロックで1、その上にもう1個積まれて2、ですね。

一方、**取引B**はどうなったでしょうか。ノード0と1の間では、ブロックに入って1承認になっていましたね。

```python
# Re-fetch transaction info:
tx1 = self.nodes[0].gettransaction(txid1)
tx2 = self.nodes[0].gettransaction(txid2)

# Both transactions should be conflicted
assert_equal(tx1["confirmations"], -2)
assert_equal(tx2["confirmations"], -2)
```

**承認数がマイナス**になっています。マイナスは、同じ粒を使う別の取引のほうがブロックに入った、という印です。

<!-- | 承認数 | 意味 |
|---|---|
| 0 | まだブロックに入っていない |
| 1以上 | ブロックに入って、その数だけ積まれている |
| マイナス | 同じ粒を使う別の取引が、その深さまで確定した | -->

取引Aが2承認、取引Bは−2です。**一度ブロックに入って1承認になった取引でも、もっと長い枝があれば負けてしまう**、ということです。

ブロックが積まれるたびに−3、−4と進むので、この値で「負けていること」と「どのくらい負けているか」の両方が分かりますね！

<!-- 前回「掘った報酬は100ブロック待たないと使えない」と読みましたが、その理由がここでつながりました。ブロックごと無かったことになる場合があるからです。 -->

また、負けた取引B自体はウォレットの記録から消えるわけではなく、マイナスのまま取引情報が残っています。これは、もし取引Aの入ったブロックがさらに別の枝に負ければ、取引Bがまた有効になる可能性があるから、のようです（ややこしい）。

<!-- もう1つ、`tx1`と`tx2`をわざわざ取り直しているのも大事な所でした。この2つは少し前にも取得していますが、変数に入っているのは取得した時点の写しです。取り直さないと、古い「承認数0」のままの値を確かめることになってしまいます。 -->

## 6. 残高チェック

```python
expected = starting_balance + 100 - 1240 + fund_foo_tx["fee"] + fund_bar_tx["fee"] + doublespend_fee
assert_equal(self.nodes[0].getbalance(), expected)

# Node1's balance should be its initial balance (1250 for 25 block rewards) plus the doublespend:
assert_equal(self.nodes[1].getbalance(), 1250 + 1240)
```

ノード0の残高からは、取引Aの1,240BTCと、その手数料が引かれています。取引Bの60BTCは引かれていません（`+ 100`は、ブロックが2個進んで、昔の報酬が2回分使えるようになった分です）。

ノード1の残高は、1,250 + 1,240です。取引Bの40と20は入っていません。3章で1,310だった残高から、60BTCが消えています。

## 読んでみて

<!-- ノード1の立場で見ると、これが二重支払いの怖さでした。3章の時点で、ノード1の残高は1,310で、40BTCと20BTCは1承認で届いていました。それがあとから消えて、別の取引に入れ替わっています（このテストでは入れ替わった先もノード1あてですが、別の人あての取引でも同じことが起きます）。もしノード1がお店で、40BTCが届いた時点で商品を渡していたら、取り返せません。 -->

取引がすぐに反映されず何ブロックか進むまで待つことは、早く送金を確認したいユーザーからしたら少々わずらわしいです。

でも、今回のように後から結果がひっくり返される可能性を考えると、かなり大事な待機時間であるということが分かりました。

<!-- 「承認を何回か待ってから入金として扱う」という習慣は、このためにあるのだと分かりました。取引所などでよく使われる目安は6承認だそうです。

- 同じ粒を使う取引は、何通でも作れる。チェーンに入るのは1つだけ
- どれが残るかは、どの取引が長いほうの枝のブロックに入ったかで決まる
- 負けた取引は、承認数がマイナスになってウォレットに残る
- 取引に手数料の欄は無い。使う粒の合計と作る粒の合計の差が手数料になる
- 一度ブロックに入った取引でも、もっと長い枝が現れれば無かったことになる
- 届いたように見えた入金が、あとから消えることがある。だから承認を何回か待つ

テストの書き方としては、ネットワークをわざと割って、片方にだけ取引を渡す、という仕掛けが面白かったです。本物のネットワークでは狙って起こせないことを、3台のノードと数行で再現していました。 -->

次は、ウォレットのバックアップと復元のテストを読んでみたいと思います。
