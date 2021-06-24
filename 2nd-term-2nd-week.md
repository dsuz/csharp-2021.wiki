# 今回のテーマ

ここまで学んできたことを復習し、飛ばした所を補完する。

# クラス・構造体

## キーワード

- クラス
- メンバー変数（フィールド・クラスフィールド）
  - ローカル変数
- メンバー関数（メソッド・クラスメソッド）
- public/private（アクセス修飾子）
- コンストラクター
- new
- インスタンス
- this
- static
- 名前空間
  - using ディレクティブ
- 構造体 (struct)
- 値型／参照型

## 参照

- 『確かな力が身につく C#「超」入門 第2版』
  - クラス → 4-2 クラスとインスタンス
  - 名前空間 → 5-4 名前空間と using ディレクティブ
  - 構造体 → 5-3 Step03 の最後
  - 値型／参照型 → 5-3 値型と参照型
- 『独習 C# 新版』
  - クラス → 第7章 オブジェクト指向構文（基本）
  - 名前空間 → 9.1 名前空間
  - 構造体 → 9.3.5 構造体
  - 値型／参照型 → 2.2.1 データ型の分類, 2.5 参照型, 3.2.1 値型／参照型による代入

# メモ

クラスは参照型、構造体は値型である。例えば以下のコードでは、int 型では値がコピーされていることがわかる。（このようなちょっとしたコードを実行するには、[paiza.io](https://paiza.io/) を使うとよいでしょう。

```c#
using System;

public class Hello
{
    public static void Main()
    {
        // 以下のプログラムにより、
        int i1 = 1;
        int i2;
        i2 = i1;	// i2 に i1 を代入する
        i1 = 2;		// 元となった i1 を更新する
        Console.WriteLine("i1: " + i1);	// i1 は更新したので "2" となる
        Console.WriteLine("i2: " + i2);	// i2 は i1 を代入した時点での値 "1" となる
    }
}
```

int 型は構造体 System.Int32 の別名 (alias) であり、実は構造体である。構造体は値型なので、このような処理をされた時に値をコピーする。i1 と i2 はそれぞれ別々のもの（インスタンス）となる。

一方、Unity で以下のコードを実行すると、異なる結果となる。

```c#
public void TestReference()
{
    GameObject go1 = GameObject.Find("Main Camera");
    GameObject go2 = go1;	// go2 に go1 を代入する
    go1.name = "ABC";
    Debug.Log(go1.name);    // go1 の名前は更新したので "ABC" となる
    Debug.Log(go2.name);    // go2 の名前も "ABC" となる
}
```

実際はここで go1 と go2 は<u>クラスのインスタンス（オブジェクト）として同じものを指している</u>。これを go1 と go2 は同じインスタンスを「参照 (refer)」しているという。NullReferenceException の Reference は、refer（動詞）の名詞型である。GameObject はクラスであり、C# ではクラスは参照型である。

Unity でよく使われる Vector2, Vector3 は構造体であり、構造体は値型である。以下のようなコードを実行するとそれがわかる。

```c#
public void TestVector1()
{
    Vector2 v1 = new Vector2(0f, 0f);
    Vector2 v2 = v1;	// v2 に v1 を代入する
    v1.x = 10f;			// 元となった v1 を更新する
    Debug.Log(v1);		// v1 は更新したので (10, 0) となる
    Debug.Log(v2);		// v2 は v1 を代入した時点での値 (0, 0) となる
}
```

インスタンスの変数となっている構造体は値の一部を更新することができない。例えば以下のコードはコンパイルエラー (CS1612) になる。

```c#
public void TestVector2()
{
    this.transform.position.x = 10f;    // y, z 座標は変えずに x 座標だけを 10 にしたい
}
```

構造体は値を取得しようとした時も、そのインスタンスのコピーから値が返されるためである。従ってそのコピーの一部を変更したとしても意味がないのでコンパイルエラーとなる。

そのような事をしたい場合は、以下のように構造体をインスタンスごと入れ替える必要がある。

```c#
public void TestVector2()
{
    // y, z 座標は変えずに x 座標だけを 10 にしたい
    Vector2 pos = this.transform.position;
    pos.x = 10f;
    this.transform.position = pos;    
}
```

Unity で提供しているライブラリでは、Color, Vector2, Vector3 などが構造体である。（構造体の方が圧倒的に少ない）

# 課題 (5点)

[問題集](https://paiza.jp/works/mondai) から C＃ を選んで「クラス・構造体メニュー」に入り、問題「[STEP: 1 クラスの作成](https://paiza.jp/works/mondai/class_primer/class_primer__make_class)」に正答せよ。
