# 今回のテーマ

- ジェネリック
  - 型パラメーターに条件を付ける
- パーシャル クラスとパーシャル メソッド
- async 修飾子、await 演算子による非同期処理

# 準備1
以下のアセットを Unity プロジェクトにインポートします

- [CSharp1-3-7.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-7.unitypackage)

# 型パラメーターに制約条件を付ける

ジェネリックで型パラメーター `<T>` を受け取った時、その T に条件（例: T が MonoBehaviour を継承したクラスであること）をつけることができる。

指定できる条件は [型パラメーターの制約](https://docs.microsoft.com/ja-jp/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters) や参考資料に詳しく書かれているが、よく使われるのは「T があるクラス、またはその派生クラスであること」と「T が特定のインターフェイスを実装していること」であり、それぞれ以下のように書く。

```c#
class ClassName<T> where T : ISomeInterface<T> // 「型 T が ISomeInterface を実装していること」という制約を付けている
{
    ...
}
```

```csharp
class ClassName<T> where T : SomeClass // ここで「型 T は SomeClass またはその派生クラスであること」という制約を付けている
{
    ...
}
```



[3rd term 4th week の「シングルトン パターンの実装方法」](https://github.com/dsuz/csharp-2021/wiki/3rd-term-4th-week#%E3%82%B7%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%88%E3%83%B3-%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3%E3%81%AE%E5%AE%9F%E8%A3%85%E6%96%B9%E6%B3%95) で触れている「ジェネリックを利用したシングルトンのベースクラスを継承して作る」で紹介している書き方は、これを使って T に条件を付けている。

# パーシャル クラスとパーシャル メソッド

「パーシャル クラス」の仕組みを使うと、一つのクラスの定義を２つのソースファイルに分けることができる。書き方としてはクラスを定義する時、partial キーワードを付けるだけでよい。

ただし、パーシャル クラスのクラス定義のすべてに partial が付いていないといけないので、パーシャル クラスにしたい時はあらかじめ決めておく必要がある（パーシャルでないクラスの定義を変更せずにメンバを追加することはできない）。

分散されたクラスのコードがどこにあるかわかりにくい時は Visual Studio を使うことで素早くメンバを探すことができる。クラスビュー（メニューの表示 > クラスビュー もしくは Shift + Ctrl + C で表示できる）から該当のクラスを選択すると、メンバの一覧が表示され、メンバをダブルクリックすると、その定義・宣言にジャンプする。

![](https://user-images.githubusercontent.com/4126881/145058608-94d32e10-d67a-44ee-a602-b181983f69e4.png)

パーシャル クラスの中では「パーシャル メソッド」を定義することができる。これは「宣言」と「定義」を別のファイルに分けることができる。今回は Main.cs に宣言、Sub2.cs に定義を書いている。

パーシャル クラスの定義があるファイルを削除してもコンパイル エラーにはならない。つまり、Sub2.cs を削除しても、コンパイル エラーにはならない。

# async 修飾子、await 演算子による非同期処理

Unity のコルーチンと似たような書き方で async, await による非同期処理を書くことができる。コルーチンは Unity の機能なので Unity でプログラミングする時にしか使えないが、async, await は C# そのものの機能であるため、Unity 以外でも C# でコーディングする時は使うことができる。

async, await を使ってコーディングしているのは [AsyncAwait.cs:27-44](https://github.com/dsuz/csharp-2021/blob/master/CSharp/Assets/_4-1%20Misc/3%20async%20await/AsyncAwait.cs#L27-L44) であるが、書き方のルールとしては以下の通りである。

1. 非同期処理を実行したい関数に async を付ける
2. 非同期処理を実行したい関数の戻り値を Task (System.Threading.Tasks.Task) 型にする
3. 非同期で実行したい処理を await Task.Run() の中に書く
   - Run() の引数は System.Action か System.Func のデリゲートを指定する
4. 作った関数を呼び出す

# 参考資料

- 型パラメーターに条件を付ける
  - 独習 C# 9.5 - ジェネリック
    - 9.5.3 - 型パラメーターの制約条件
- パーシャル クラスとパーシャル メソッド
  - 独習 C# 9.4 - 特殊なクラス
    - 9.4.2 パーシャルクラス
    - 9.4.3 パーシャルメソッド
- async 修飾子、await 演算子による非同期処理
  - 独習 C# 11.1 - マルチスレッド処理
    - 11.1.4 async 修飾子と await 演算子