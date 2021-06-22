# 今回のテーマ

Unity で C# を使う

# 今回の内容

Unity で最低限必要な関数、変数、クラス、メンバ変数、メンバ関数について一通り知っておく。

# 準備

1. 新しく Unity のプロジェクトを作る
   - プロジェクト名は "CSharp 1" のように「何のためのプロジェクトなのか」区別できる名前を付けること
2. [CSharp1-1-5.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-1-5.unitypackage) をダウンロードしてプロジェクトにインポートする
3. Project のフォルダ "_05 Basic" の下にある各シーンを開いて実行し、動くことを確認しておくこと

# よく使われるもの一覧 (Unity)

1. Unity でよく使われる**関数** 1
   - **Start() 関数** - 最初の Update() が呼ばれる前に一度だけ呼ばれる
   - **Update() 関数** - 1フレームに一回呼ばれる
   - **Debug.Log() 関数** - 引数に指定した文字列を Console に出力する
2. Unity でよく使われる**クラス** 1
   - Input クラス - デバイスによる入力を検出するクラス
     - **Input.GetAxisRaw() 関数** (static) - 引数に "Horizontal", "Vertical" を指定することで、それぞれ水平・垂直方向の入力の状態を取得する
       - Input.GetAxis() という関数もあるが、GetAxisRaw() に比べると、あまり使わないと思います
     - **Input.GetButtonDown() 関数** (static) - 引数に指定したボタンが「押された」ことを検出する
     - Input.GetButtonUp() 関数 (static) - 引数に指定したボタンが「離された」ことを検出する
     - Input.GetButton() 関数 (static) - 引数に指定したボタンが「押されている」か「押されていない」かを検出する
     - Input.GetMouseButtonDown() 関数 (static) - 引数に指定したマウスのボタンが「押された」ことを検出する
     - GetMouseButtonUp() 関数 (static) - 引数に指定したマウスのボタンが「離された」ことを検出する
     - GetMouseButton() 関数 (static) - 引数に指定したマウスのボタンが「押されている」か「押されていない」かを検出する
     - Input.mousePosition プロパティ (static) - マウスカーソルのスクリーン座標を取得する
     - Input.GetKey() 関数 (static) - 引数に指定されたキーが「押されている」か「押されていない」かを検出する（なるべく使わない方がよいが、やむを得ない場合は使ってもよい）
       - Input.GetKeyDown(), Input.GetKeyUp() も同様
3. Unity でよく使われる**変数**
   - **this.enabled** - スクリプトが追加されている GameObject のアクティブ/非アクティブの状態を取得もしくは設定する
   - **this.gameObject** - スクリプトが追加されている GameObject を取得する（自分自身を Destroy する時に指定する）
   - **this.tag** - スクリプトが追加されている GameObject の Tag を取得もしくは設定する
   - **this.transform** - スクリプトが追加されている GameObject の Transform コンポーネントを取得もしくは設定する
   - this.name - スクリプトが追加されている GameObject の名前を取得もしくは設定する
4. Unity でよく使われる**クラス** 2
   - **Transform クラス** - GameObject の座標 (position)・回転 (rotation)・縮尺 (scale) と**親子関係**を制御する
     - Transform.position プロパティ - GameObject の座標を取得または設定する
     - Transform.localScale プロパティ - GameObject の縮尺を取得または設定する
     - Transform.parent プロパティ - 親となっているオブジェクト（の Transform）を取得する
     - Transform.up プロパティ - オブジェクトの上方向がどの向きか取得する、もしくは**上方向を設定する**（ベクトルを指定することでそちらに向ける）
       - Transform.right は同様に「右方向」を取得もしくは設定する
     - Transform.Find() 関数 - 子オブジェクトの中から、引数に指定した名前のオブジェクトを探して取得する
     - Transform.Rotate() 関数 - オブジェクトを回転させる
     - Transform.SetParent() 関数 - 引数に GameObject の transform を指定して呼び出すと、その GameObject の子になる
     - Transform.Translate() 関数 - 引数に指定した方向に GameObject を移動させる
   - **Vector2 (Vector3) 構造体**（※現時点では構造体はクラスと同じと理解してよい）
     - Vector2.x プロパティ - x 成分
     - Vector2.y プロパティ - y 成分
     - Vector3.z プロパティ - z 成分（Vector2 には存在しない）
     - Vector2.down プロパティ (static) - (0, -1) のベクトルを表す
       - Vector2.left, Vector2.up, Vector2.left, Vector2.right も同様によく使う
     - Vector2.magnitude プロパティ - ベクトルのスカラー値を取得する
     - Vector2.normalized プロパティ - ベクトルの単位ベクトルを返す
     - Vector2 コンストラクタ - new キーワードを使って新しい Vector2 のインスタンスを生成する
     - Vector2.Distance() 関数 (static) - 引数に指定した 2 点間の距離を返す
   - Rigidbody2d クラス - 物理的（力学的）挙動を制御する（2D のみ。3D の場合は Rigidbody クラスを使う）
     - **Rigidbody2d.velocity プロパティ** - 速度ベクトルを取得または設定する
     - **Rigidbody2d.AddForce() 関数** - 引数に指定した力を加える**（モードが 2 つあることに注意すること）**
5. Unity でよく使われる**関数** 2
   - **OnCollisionEnter2D() 関数** - スクリプトを追加した GameObject のコライダーと、他の GameObject のコライダーが衝突した時に呼ばれる（どちらかの GameObject に **Rigidbody2D コンポーネントが追加されている必要がある**）
     - OnCollisionExit2D(), OnCollisionStay2D() も、しばしば使われる
     - 2D の時のみ使う（3D の時は OnCollisionEnter, OnCollisionExit, OnCollisionStay が使われる）
   - **OnTriggerEnter2D() 関数** - OnCollisionEnter2D と似ているが、どちらかあるいは両方のコライダーがトリガーモードである時に呼ばれる（どちらかの GameObject に **Rigidbody2D コンポーネントが追加されている必要がある**）
     - OnTriggerExit2D もよく使われる/OnTriggerStay2D も、しばしば使われる
     - 2D の時のみ使う（3D の時は OnTriggerEnter, OnTriggerExit, OnTriggerStay が使われる）
   - OnDestroy() 関数 - 自分自身が破棄された時に呼ばれる
   - **Destroy() 関数** - 引数に指定した GameObject を破棄する（自分自身を破棄したい時は Destroy(this.gameObject); と書く）
   - **Instantiate() 関数** - 引数に指定した GameObject（シーン上の GameObject もしくはプレハブ）を複製もしくは新たに生成する
   - **GetComponent\<T\>() 関数** - T に指定したコンポーネントを取得する
     - 単に GetComponent\<T\>() を呼び出すと、スクリプトが追加されている GameObject に追加されているコンポーネントを取得する
     - 他の GameObject に追加されているコンポーネントを取得したい時は、(GameObject のインスタンス).GetComponent\<T\>() と書いて呼び出す
6. Unity でよく使われる**クラス** 3
   - GameObject クラス
     - **GameObject.Find() 関数** (static) - 引数に指定した名前の GameObject を検索して取得する
       - GameObject の名前が重複していると、重複しているもののうち、どれが取得されるかわからないので注意すること
       - GameObject.FindWithTag(), GameObject.FindGameObjectsWithTag() も、しばしば使われる（前者は指定した Tag が設定されている GameObject を検索して一つ取得する、後者は一つではなく「全て」取得する）
       - GameObject.Find() 関数は「GameObject A に追加したスクリプトから別の GameObject B を操作する」時に使うもっともシンプルなやり方だが、慣れていって他の方法も使えるようになるとあまり使わなくなってくる
7. その他よく使われるルール
   - C# スクリプトは GameObject にアタッチし、その GameObject がシーン上になければ動かない（スクリプトを作っただけでは動かない）
   - スクリプトのメンバー変数を public にしておくと、Inspector から値を設定することができる
   - スクリプトのメンバー変数が private の時でも、[SerializeField] 属性を指定すれば Inspector から値を設定することができる
   - スクリプトのファイル名（アセット名）と、スクリプト内のクラス名が一致していないと、そのスクリプトは GameObject に追加することができない（エラーが表示され、追加することができない）

# 入力検出と Input Manager (Unity)

Input.GetAxis()/GetAxisRaw() の引数には "Vertical", "Horizontal" が指定できる。これはコントローラーの左スティック、キーボードの WASD、キーボードのカーソルキーに対応し、垂直・水平方向の入力値（float 型）を取得できる。また、"Mouse X", "Mouse Y" を指定すると、マウスの動き、ジョイスティックの右スティックの値を取得できる。

Input.GetButton()/GetButtonDown()/GetButtonUp() の引数には、以下の文字列を指定して入力（戻り値）を bool 型で受け取る。

- "Fire1": コントローラーの A ボタン、キーボードの左 Ctrl、マウスの左クリック
- "Fire2": コントローラーの B ボタン、キーボードの左 Alt、マウスの右クリック
- "Jump": コントローラーの Y ボタン、キーボードのスペースキー

これらの文字列とキー・ボタンの関係は Input Manager から設定することができる。Input Manager はメニューの Edit > Project Settings... から Input Manager を選ぶと設定できる。

![](https://user-images.githubusercontent.com/4126881/119265603-3a6c0600-bc22-11eb-9351-a693aea5af51.png)

Input.GetKey() 系の関数は「引数に指定したキーボードのキー」の入力を検出するが、それらはなるべく使わずに Input Manager を使って入力を検出した方がよい。理由は「後でキーアサインを変更する時に、コードを変更しなくてよい」「コントローラー対応をする時にコードを追加・修正・変更しなくてよい」からである。

Unity が対応しているコントローラーは XInput 規格です。XInput に対応したコントローラーを用意しておいた方がよいでしょう。

**参考:**

- [Unity ユーザーマニュアル: Input Manager](https://docs.unity3d.com/ja/2019.4/Manual/class-InputManager.html)

# GetComponent\<T\>() 関数 (Unity)

スクリプトに GetComponent\<T\>() と書いて関数を呼ぶと、そのスクリプトが追加されている GameObject に追加されているコンポーネント T を戻り値として返す。例えば、スクリプトから「そのスクリプトが追加されている GameObject に追加されている Rigidbody2D コンポーネント」を取得したい時は、次のように書く。

```
Rigidbody2d rb = GetComponent<Rigidbody2D>();
```

rb は変数名なので自由に名づけることができる。このようにして変数にコンポーネントを代入（取得）しておき、メンバ変数に値を代入して設定を変えたり、関数を呼び出して動かしたりすることができる。

なお、Transform コンポーネントはわざわざ GetComponent 関数を呼び出さなくても this.transform と書くことでアクセスできる。

「他の GameObject を操作したい」場合は、GameObject クラスのメンバ関数として GetComponent 関数を呼び出すと、その GameObject の指定したコンポーネントを取得できる。例えば次のように書く。

```
GameObject go = GameObject.Find("Player");
SpriteRenderer sprite = go.GetComponent<SpriteRenderer>();
```

# オートコンプリート (Visual Studio)

Visual Studio のオートコンプリート（自動補完）機能を有効に使いましょう。例えば、以下の場合に使えます。

- コンポーネントを変数に取得した時、どんな変数（プロパティ）や関数があるかを調べるには、(変数名). のように "." を入力すると候補一覧が表示される
- OnCollisionEnter2D などの関数を定義する時は、クラスのメンバ関数を定義すべき所で "On" と入力すると一覧として表示される
  - このようにすれば、引数の型を間違えたりすることもなくなる
- Destroy や GetComponent を入力する時も、途中まで入力すると「そこでその関数を使える場面では」補完してくれて、関数名の後に (（丸括弧開く）を入力すると、引数に何を指定するのか表示される
- コード内でどのような変数を使えるかを調べるには、"this." と入力すると候補一覧が表示される

一覧が表示されている時には、カーソルキーの上下で一覧から項目を選び、TAB キーで確定します。

| ![](https://user-images.githubusercontent.com/4126881/119267937-a141ed00-bc2b-11eb-8777-df5eee07bf16.gif) |
| ------------------------------------------------------------ |
| ![](https://user-images.githubusercontent.com/4126881/119267938-a43cdd80-bc2b-11eb-8019-cd4d2f11e420.gif) |
| ![](https://user-images.githubusercontent.com/4126881/119267940-a4d57400-bc2b-11eb-846a-32288a7e175c.gif) |
| ![](https://user-images.githubusercontent.com/4126881/119268853-c0427e00-bc2f-11eb-819d-18c64cbd31d7.gif) |

#  参照

- 『Unityの教科書』
  - C# スクリプトについて「Chapter 2 C# スクリプトの基礎」を見ておきましょう
  - Vector クラス - 2-9 Vector クラスを使ってみよう
  - 入力を検出してオブジェクトを動かす - 6-5 入力に応じてプレイヤを動かそう
    - ただし、Input.GetKey() 系の関数を使っているので、その点は注意すること
- 『現場ですぐに使える！ Unity 2019逆引き大全319の極意』
  - 入力の検出について以下で説明されている
    - 041 Input.GetButton処理とは
    - 042 Input.GetKeyDown処理とは
    - 043 Input.GetKey処理とは
    - 044 Input.GetButtonUp処理とは
