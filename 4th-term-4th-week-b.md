# 今回のテーマ

- タプル
- アップキャスト ダウンキャスト
  - ボクシング アンボクシング

- プリプロセッサ ディレクティブ
  - プラットフォーム依存コンパイル


# 準備
[CSharp1-4-5.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-4-5.unitypackage) をダウンロードして Unity のプロジェクトにインポートする。Assets/_4-3/ 以下に今回の内容がある。

# タプル

何か処理をして、メソッドから**複数の**（型の異なる）戻り値を受け取りたいことがある。これまで知っている方法では、以下の方法がある。

1. out (ref) パラメーター修飾子を使う。Unity では RayCast の処理で使われている。
2. クラスまたは構造体として値を返す。もしくは新しいクラスまたは構造体を定義し、それを使って値を返す。

これ以外に「タプル」を利用して複数の値を受け渡すことができる。タプルとは**匿名の**「public のメンバ変数のみを持ち、メソッドを持たない」クラスまたは構造体のようなもの、つまり C 言語（C++ ではない）の構造体のような仕組みを提供する。

## 参照

- 独習 C# 7.6.7 - タプル

# アップキャスト・ダウンキャスト

あるクラスのインスタンスは、その基底クラス型の変数に代入することができる。これをアップキャストという。Unity では、以下のような場面でよく使われる。

1. BoxCollider, SphereCollider, MeshCollider などのコンポーネントは Collider クラスを継承しているので、Collider クラスとして扱える。例えば OnTriggerEnter メソッドの引数の型は Collider であるが、この引数には BoxCollider, SphereCollider, MeshCollider などの変数が渡されてくる。「Collider クラス」そのものはコンポーネントではないので、Add Component しても出てこない。
2. SpriteRenderer, MeshRenderer, LineRenderer などのコンポーネントは Renderer クラスを継承しているので、Renderer 型の変数に入れることができる。

使用例としては、TupleTest.Update() 内の処理を参照してください。

特に、値型の変数（つまり構造体）を参照型にキャストすることをボクシング、その逆をアンボクシングという。

## 参照

- アップキャスト・ダウンキャスト
  - 独習 C#
    - 8.2.7 - 参照型における変換
    - 8.2.8 - 型の判定
- ボクシング・アンボクシング
  - 独習 C# 9.6.5 - ボクシングとアンボクシング

# プリプロセッサ ディレクティブ

プリプロセッサ ディレクティブを使うと、コンパイラーに対して命令することができる。Unity では「プラットフォームごとに違うコードを実行させる」目的でよく使われる。

[プラットフォーム依存コンパイル](https://docs.unity3d.com/ja/2018.4/Manual/PlatformDependentCompilation.html) のページに、各プラットフォームごとにどのようなシンボルを使うのか一覧されている。または #if UNITY などと入力すれば、Visual Studio によって候補が一覧される。

## その他の Unity 上での例

エディタースクリプト（つまり UnityEditor 名前空間を使ったスクリプト）を通常のフォルダに置いた状態でビルドすると、以下のようなコンパイル エラーが出ることがある。

```
Assets\_4-3\Preprocessor Directives\MyEditorScript.cs(10,31): error CS0246: The type or namespace name 'EditorWindow' could not be found (are you missing a using directive or an assembly reference?)
```

これは、Unity Editor 上では UnityEditor 名前空間のクラスを使えるが、**ビルドした環境にはそのクラスが存在しないため**である。このような場合は以下の対処ができる。

1. そのスクリプトを削除してしまう
2. そのスクリプト全体を #if UNITY_EDITOR ~ #endif で囲む
3. そのスクリプトを Editor という名前のフォルダに入れる

理屈としては 1. 2. の対処方法も可能ではあるが、通常はそうはしない。3. の方法で解決する。たまに十分にテストされていないアセットで、通常のフォルダにエディタースクリプトを置いているものがあるので、問題が起きた時には適切に対処しましょう。

## 参照

1. 独習 C# 4.4.2 - プリプロセッサディレクティブ
2. Editor フォルダについて
   - [Unity ユーザーマニュアル - 特殊なフォルダー名](https://docs.unity3d.com/ja/2018.4/Manual/SpecialFolders.html)
