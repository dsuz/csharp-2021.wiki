# 今回のテーマ

1. enum（列挙型）
2. List
3. Dictionary

# 準備 1
1. [CSharp1-2-3.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-2-3.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
2. Project のフォルダ "_2-3 enum" の下にある 2DTopView シーンを開いて実行し、動くことを確認しておくこと

# enum（列挙型）

ゲームを作っていると、フラグが増えてきてその管理が煩雑になったりする。また、状態管理の際に、状態を 0, 1, 2 などで管理したくなることがある。（例: ゲーム開始 = 0, ゲーム中 = 1, やられた = 2, クリアー = 3）

このような時に enum を使うと、新しい名前を持つ定数を定義することができる。

## 例題

1. 2DTopView シーンは「紫のエリアに入ると毒を受け、ライフが減っていく」「黄色のエリアに入ると麻痺して、移動速度が遅くなる」「ライフが 0 になると死んでしまい、動けなくなる」「水色のエリアに入ると、毒・麻痺は回復する」という仕様になっている
2. 毒・麻痺・死の状態はそれぞれ m_isPoisoned, m_isParalyzed, m_isDead というフラグで管理されている
3. これらのフラグを一元化し、プレイヤーの状態を表す m_state で管理するようにプログラムを修正せよ

# 準備 2

1. [CSharp1-2-3.zip](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-2-3.zip) をダウンロードし、展開する
2. 展開した .sln ファイルを Visual Studio で開く
   - **注: zip ファイルは必ず展開すること。** 圧縮フォルダの中にある .sln ファイルを開いても正しく動作しません。
3. ソリューション エクスプローラーの Program.cs をダブルクリックして、ソースコードを表示する
4. ソースコードが表示されたら、F5 を押して、実行できることを確認しておくこと

# List

配列は「同じデータ型の複数の値をまとめて扱う」のに便利ですが、「要素数を増やす」「要素を削除する」「間に値を挿入する」などの操作が面倒です。このような操作をしたい場合には List を使うとよいでしょう。

## 課題（各２点）

ListExercise01, ListExercise02 関数を作れ。関数の仕様については関数のコメントを参照すること。

## 例題

paiza の 問題「[STEP: 1 クラスの作成](https://paiza.jp/works/mondai/class_primer/class_primer__make_class)」を List を使って解答せよ

# Dictionary

配列や List は添字がキーとなっているが、Dictionary を使うと int 以外の任意の型をキーに使う事ができる。もちろん int をキーに使うこともできて、連続した自然数以外の整数をキーにすることができる。

# 参照

- 『確かな力が身につく C#「超」入門 第2版』
  - enum については記述なし
  - List, Dictionary → 5-1 コレクションでデータをまとめて扱う
- 『独習 C# 新版』
  - enum
    - 9.3.1 列挙型の基本
    - 9.3.2 列挙型のさまざまな宣言
    - 9.3.3 列挙型の招待
  - List → 6.2.1 List
  - Dictionary → 6.4.1 Dictionary

# 課題 (18点)

[paiza ラーニングの C# 入門編](https://paiza.jp/works/cs/primer) の [C#入門編9: Dictionaryの基礎](https://paiza.jp/works/cs/primer/beginner-cs9) の演習問題（9 問）に正答する。
