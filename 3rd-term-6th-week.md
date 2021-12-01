# 今回のテーマ

- ユーザー定義型（自分で作ったクラスや構造体）に機能を追加する
  - IComparable インターフェイスを継承して比較可能にする
  - 演算子をオーバーロードして新たな演算を定義する
  - ToString() をオーバーライドしてログ出力などをしやすくする

# 準備1
以下のアセットを Unity プロジェクトにインポートします

- [CSharp1-3-6.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-6.unitypackage)

# ユーザー定義型

自分で作った型をユーザー定義型 (user-defined types, UDT) と言います。カスタム クラスとか自作クラスとも言います。ただし、構造体も型ですから、ユーザー定義型というのが正確です。

Unity 上で C# でコンポーネントを作った時、コンポーネントはクラスですから、コンポーネントはユーザー定義型です。

もちろん Unity 上でも、MonoBehaviour を継承せずにユーザー定義型を作って、データを扱うための型を定義することができます。

ユーザー定義型を作った時、今回学ぶことをしておかないといろいろと不便な事があります。例えば、Vector3 は Unity によって定義されている構造体ですが、Vector3 と Vector3 は足すことができます。しかし、Vector3 と Vector3 は比較することができません。なぜならそれは定義されていないからです。また、Vector3.ToString() を呼ぶと、戻り値として (x, y, z) の形式で x 要素, y 要素, z 要素を文字列で受け取れます。これによりログ出力した時に見やすくなります。

このように、自分で作ったユーザー定義型にも 比較・演算・文字列への変換を定義しておくことでデータの操作等が簡単にできるようになります。

# IComparable インターフェイス

IComparable インターフェイスを継承して CompareTo メソッドを実装することにより、そのクラスのインスタンスはソート可能になる。[CompareTo メソッドは object 型を引数にとり、int 型の値を返す。](https://docs.microsoft.com/ja-jp/dotnet/api/system.icomparable.compareto)

引数として受け取る object 型の値は、現在のインスタンスと比較するインスタンスであり、戻り値としては、以下の要領で「負の値」「0」「「正の値」を返す。

1. 現在のインスタンスを比較対象のインスタンスより昇順ソートの順番で前としたい時、負の値を返す
2. 現在のインスタンスを比較対象のインスタンスより昇順ソートの順番で後ろとしたい時、正の値を返す
3. 現在のインスタンスと比較対象のインスタンスを昇順ソートの順番で同じ、としたい時、0 を返す

今回のサンプルでそれを実装しているのは [Classes3_6.cs:39-53](https://github.com/dsuz/csharp-2021/blob/d5be20959c41a8d3603cc2212256d8a34a90a153/CSharp/Assets/_3-6%20Compare%20and%20Overload%20Operator/Classes3_6.cs#L39-L53) です。これにより、ボタンをクリックして DataLoader.SortGearData() を呼び出した時に Sort() メソッドで簡単にソートすることができるようになります。このサンプルでは Gear クラスを ID 順でソートするように定義してあります。

[Classes3_6.cs:41](https://github.com/dsuz/csharp-2021/blob/d5be20959c41a8d3603cc2212256d8a34a90a153/CSharp/Assets/_3-6%20Compare%20and%20Overload%20Operator/Classes3_6.cs#L41) で、受け取った object を Gear にキャストしていますが、「キャストができない場合はどうするのか」という疑問が生まれるかもしれません。大丈夫です。これはソートする時に使われ、List や配列は同じ型の要素しか持てないため、そのようなケースはありません。

しかし、プログラミングとして正確に書きたい場合は、IComparable の代わりに 
```
IComparable<T>
```
を使うとよいでしょう。今回の場合は
```
IComparable<Gear>
```
になります。そうすれば CompareTo メソッドの引数の型は Gear となり、若干コードは書きやすくなるでしょう。

# 演算子のオーバーロード

ユーザー定義型に対して演算を定義したいことがある。そのような時、[オーバーロード可能な演算子](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/operators/operator-overloading#overloadable-operators) に挙げられている演算子はオーバーロードして自分で演算を定義することができる。

今回のサンプルでは [Classes3_6.cs:71-77](https://github.com/dsuz/csharp-2021/blob/d5be20959c41a8d3603cc2212256d8a34a90a153/CSharp/Assets/_3-6%20Compare%20and%20Overload%20Operator/Classes3_6.cs#L71-L77) で Gear 同士の足し算を定義しています。Gear はアイテム（装備）のデータですが、足し算によりアイテムを「合成」し、和として新たなアイテムが得られるようにしています。得られるアイテムはランダムです。ボタンをクリックして InventoryTest.Fusion() を呼び出した時にアイテムを合成しています。

# ToString() のオーバーライド

ToString() メソッドの一般的な役割は、「インスタンスの文字列表現を返す」である。UnityEngine.Vector3 や UnityEngine.Color, System.DateTime などがわかりやすい。

ユーザー定義型でも、そのクラスのインスタンスに格納されているデータの文字列による表現を簡単にわかりやすく取り出したいケースは頻繁にある。そのような場合は、適宜 ToString() メソッドをオーバーライドし、適切な文字列表現を返す処理を追加する。

# 参考資料

- 演算子のオーバーロード
  - 独習 C# 9.7 - 演算子のオーバーロード
- ToString メソッドのオーバーライド
  - 独習 C# 9.6.2 - オブジェクトの文字列表現を取得する ― ToString メソッド
