# 今回のテーマ

- [イテレーター](https://ja.wikipedia.org/wiki/%E3%82%A4%E3%83%86%E3%83%AC%E3%83%BC%E3%82%BF)
  - IEnumerator（とコルーチンの関係）
  - IEnumerable（と Collectionの関係）



# 準備
[CSharp1-4-6.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-4-6.unitypackage) をダウンロードして Unity のプロジェクトにインポートする。Assets/_4-4 IEnumerator and IEnumerable/ 以下に今回の内容がある。

# 参考資料

- 独習 C#
  - 7.6.9 - イテレーター

# IEnumerator

[IEnumerator](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.ienumerator) は繰り返し処理（反復処理）をサポートするインターフェイスである。IEnumerator は MoveNext() というメソッドを持つ。IEnumerator を戻り値とするメソッドを呼び、戻り値を受け取ってそのインスタンスの MoveNext() を呼ぶと、関数内の次の yield return まで処理が実行される。つまり、一つのメソッド内の処理が MoveNext() を呼ぶ度に分割して実行される。MoveNext() を呼ぶ度に、前回の続きから処理が実行される。

## コルーチンとの関係

教材のサンプルシーン "IEnumerator and IEnumerable" を実行して「IEnumerator のみを使った非同期処理」ボタンをクリックすると、非同期で（時間のかかる）素数判定処理が実行される。アニメーションが止まらないことにより非同期であることがわかる。この処理はコルーチン等を使わずに非同期を実現している。IEnumerator の特性を利用して、時間のかかる素数判定処理のループを「Update() が実行される度に一回ずつ」回すことにより疑似的に並列処理を実現している。

Unity のコルーチンはこのような処理（Update() ごとの MoveNext()）を内部的に隠すようなやり方で実現している。

ただし処理によっては、このやり方だとパフォーマンスが落ちる（完了までに時間がかかる）。今回の素数判定の処理においては、非同期的に行った素数判定にかかる時間と、同期処理した素数判定では、非同期的に処理した方が圧倒的に時間がかかることによりわかる。これは Update() ごとに MoveNext() を行っているためで、Update() が呼ばれる頻度がフレームレートであるためである。

コルーチンを使った場合も、同様にパフォーマンスが落ちることから、Unity は内部的に Update() で MoveNext() を呼んでいるであろうことが推測できる。

# IEnumerable

[IEnumerable](https://docs.microsoft.com/ja-jp/dotnet/api/system.collections.ienumerable) は反復処理をサポートする列挙子を公開するインターフェイスである。というと難しいが、この型の値を foreach ループの in の後ろに置くことで、次の yield return まで処理を実行し、最後まで処理が終わったらループを抜けるという処理を書ける。

## Collection との関係

foreach ループの in の後ろには、配列・List・Dictionary 等の Collection を置くことができる。この事は言い換えると、「in の後ろには IEnumerable インターフェイスを実装した型の値を置くことができる。Collection は IEnumerable を継承している。IEnumerable を継承していない型の値は in の後ろに置くことはできない。」ということである。
