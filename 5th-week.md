# 今回のテーマ

Unity で使われるクラス・関数・プロパティについて学ぶ。

# 今回の内容



# 準備



# よく使われるもの一覧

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
   - **GetComponent<T>() 関数** - T に指定したコンポーネントを取得する
     - 単に GetComponent<T>() を呼び出すと、スクリプトが追加されている GameObject に追加されているコンポーネントを取得する
     - 他の GameObject に追加されているコンポーネントを取得したい時は、(GameObject のインスタンス).GetComponent<T>() と書いて呼び出す
6. Unity でよく使われる**クラス** 3
   - GameObject クラス
     - **GameObject.Find() 関数** (static) - 引数に指定した名前の GameObject を検索して取得する
       - GameObject の名前が重複していると、重複しているもののうち、どれが取得されるかわからないので注意すること
       - GameObject.FindWithTag(), GameObject.FindGameObjectsWithTag() も、しばしば使われる（前者は指定した Tag が設定されている GameObject を検索して一つ取得する、後者は一つではなく「全て」取得する）
       - GameObject.Find() 関数は「GameObject A に追加したスクリプトから別の GameObject B を操作する」時に使うもっともシンプルなやり方だが、慣れていって他の方法も使えるようになるとあまり使わなくなってくる
7. その他よく使われるルール
   - スクリプトのメンバー変数を public にしておくと、Inspector から値を設定することができる
   - スクリプトのメンバー変数が private の時でも、[SerializeField] 属性を指定すれば Inspector から値を設定することができる
   - スクリプトのファイル名（アセット名）と、スクリプト内のクラス名が一致していないと、そのスクリプトは GameObject に追加することができない（エラーが表示され、追加することができない）

# 入力検出と Input Manager

# GetComponent<T>() 関数

# オートコンプリート




# 参照

- 『現場ですぐに使える！ Unity 2019逆引き大全319の極意』
  - 入力の検出について以下で説明されている
    - 041 Input.GetButton処理とは
    - 042 Input.GetKeyDown処理とは
    - 043 Input.GetKey処理とは
    - 044 Input.GetButtonUp処理とは
- 『楽しく学ぶ Unity 2D 超入門講座』

# 課題（8~10点）


