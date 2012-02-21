Parseqの利用法について説明します。

# 入力用のStreamを作る

Parseqは標準では入力用Streamを提供していません。ユーザーが独自にParseq.Stream<TToken>クラスを継承した入力用のStreamを実装する必要があります。Streamは双方向連結リストのような構成になっていますがParseq標準のコンビネータはどれもRewindを利用しないのでCanRewindを常にfalseを返すように変更すれば巻戻し処理の実装を回避できます。

# Parserを組み合わせて目標のParserを作る

Parseqはパーサコンビネータの考えに基づいて設計されています。パーサコンビネータは小さなパーサを組み合わせて目標のパーサを組み上げます。例を挙げましょう。数字以外の任意の文字列にマッチするパーサを作ってみます。

>// using Parseq.Combinators
>Chars.Digit()

これは数値にマッチするパーサです。このパーサを否定して数値以外にマッチするパーサを作ってみます。

>// using Parseq.Combinators
>Chars.Digit().Not()

Not<TToken,TResult>(this Parser<TToken,TResult>)はParseq.Combinator内の拡張メソッドです。これは入力に与えられたパーサが失敗すれば成功し、成功すれば失敗するパーサです。この時、入力は消費しません。PEG(Parser Expression Grammer)のNot述語に対応しています。

任意の文字にマッチするパーサは Parseq.Combinators.Chars.Any()です。これと先ほどのParserを組み合わせて目標のパーサを組み上げます。

> var parser = from x in Chars.Digit().Not()
>              from y in Chars.Any()
>              select y;

Parseqではクエリ構文を用いてパーサを組み上げます。 from x in parser で パーサが成功した時の戻り値がxに格納されます。
from を重ねると PEGでいう「並び」に相当し、重ねたparserが全て成功すれば全体の（組み合わせた）パーサも成功します。逆に重ねたパーサのうちの一つでも失敗すれば全体も失敗します。パーサが失敗した場合は入力はパースの開始位置までバックトラックされます。

# 作ったParserをテストする

>  var parser = from x in Chars.Digit().Not()
>              from y in Chars.Any()
>              select y;
>  char result; ErrorMessage error;
>  switch(parser(new InputStream("a")).TryGetValue(out result,out error)){
>     case ReplyStatus.Success:
>        // 成功時の処理
>        break;
>     case ReplyStatus.Failure:
>        //　失敗時の処理
>        break;
>     case ReplyStatus.Error:
>        // パーサがエラーを投げた時の処理
>        break;
> }




