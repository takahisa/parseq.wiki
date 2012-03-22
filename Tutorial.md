## 準備 - Preparation 
Parseqのセットアップについては Download & Installのページを参照してください。

>_About setup for Parseq, see Download & Install page._

Parseqは動作に入力用のストリームを必要としますが、標準ではそれは提供されません。

ユーザーがParseq.Stream<TToken>を実装したクラスを実装する必要があります。

>_Parseq needs input-stream, but don't outfit it by default._

>_you have to implement Parseq.Stream class._

## 最初の一歩 - First Step
Parseqを使って、Twitter IDをパースするパーサを作ってみましょう。

Twitter IDにマッチする正規表現は@[a-z0-9_]{1,15}です。これをParseqで表現します。

> let you make twitter-id parser using Parseq.

> to match twitter-id regular expression is @[a-z0-9_]{1,15}. it will be express by Parseq.

`
var twitterId = from x in '@'.Satisfy()
                from y in Chars.Letter().Or(Chars.Digit()).Many(1,15)
                select (new []{ x }).Concat(y);
`





