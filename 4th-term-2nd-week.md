# 今回のテーマ

- UnityEvent
- トラブルシューティング
- 機能を追加する

# 教材をセットアップする

1. パッケージ Cinemachine, ProBuilder がプロジェクトに追加されていない場合は追加する
2. 今回の教材では以下のアセットを使っているので、Asset Store からダウンロードしてインポートする
   - フォントアセット [Free Pixel Font - Thaleah](https://assetstore.unity.com/packages/2d/fonts/free-pixel-font-thaleah-140059)
3. [CSharp1-4-2.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-4-2.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
4. インポートしたシーン Assets/_4-2 UnityEvent/ShootingGame を開いて実行する
   - マウスで照準が動き、左クリックで音が出て画面が揺れれば問題ありません

# 仕様

このゲームの仕様は以下の通り。

1. 操作方法は画面に表示されている通りである
2. 敵を撃つと、各々の敵 (GunEnemyController コンポーネント) に設定された点数を獲得する
3. 敵は最初、壁の後ろに隠れているが、ランダムな間隔で立ち上がり銃を構えてこちらを攻撃してくる
4. 敵が立ち上がり銃を構えている時はこちらから撃つことができる
5. 敵に攻撃を当てると、得点し、敵はすぐに壁の後ろに隠れる
6. 敵が銃を構えてから時間が経過する（この時間はランダムである）と、敵は銃を撃つ
7. 敵に銃を撃たれた時は、こちらのライフが１つ減る
8. ライフが 0 になったらゲームオーバーになり、画面をクリックするとゲームはリスタートする

# UnityEvent

[UnityEvent](https://docs.unity3d.com/ja/2019.4/ScriptReference/Events.UnityEvent.html) 型のメンバ変数を SerializeField（もしくは public）にすることで、インスペクターから GameObject を指定してコンポーネント・メソッド・引数を（複数）指定できる。UnityEvent.Invoke() を呼ぶことで、UnityEvent 型の変数にセットされたメソッドやプロパティを全て呼び出すことができる。つまり「ゲームオブジェクトを指定して」「GetComponent し」「メソッドあるいはプロパティを呼び出す・もしくは値をセットする」という処理は、UnityEvent 型の変数を使う事で、非常に少ないコードで実行することができるし、またコードを変更せずに後から処理を追加することができる。

今回のサンプルでは UnityEvent を駆使して、少ない・短いコードでゲームを作っている。

UnityEvent を有効に使うことで、コンポーネントの呼び出しをコードで書く必要がなくなり、制作速度はかなり速くなる。プロトタイピングやゲームジャムには非常に有効である。

一方、UnityEvent を使ってプレハブを作った場合、特にそれを実行中に動的にインスタンス化する場合、**プレハブの外部にある GameObject を参照したままプレハブ化することはできない**ため、かえって手間がかかるケースがある。今回のサンプルでは GunManEnemyPrefab がそれにあたる。このプレハブは GunManEnemyController コンポーネントの OnShoot 変数に対して、インスタンス化した GameObject 毎にその時に実行される処理を設定しなければならない。

実行中に動的にインスタンス化する場合は、[Button の OnClick にメソッド等を追加する時と同じ要領](https://docs.unity3d.com/ja/2018.4/ScriptReference/UI.Button-onClick.html)で [UnityEvent 型の変数にメソッドを割り当てることができる](https://docs.unity3d.com/ja/2018.4/ScriptReference/Events.UnityEvent.AddListener.html)。ただし、スクリプトからメソッドを割り当てた場合は、**インスペクターにはそれらが表示されない**ことに留意しておくこと。

# 課題

## 課題 １

シーンを実行すると、以下のエラーが記録される。

```
NullReferenceException: Object reference not set to an instance of an object
GameManager.Start () (at Assets/_4-2 UnityEvent/Scripts/GameManager.cs:57)
```

また、攻撃を受ける度に以下のエラーが記録される。

```
NullReferenceException: Object reference not set to an instance of an object
GameManager.Hit () (at Assets/_4-2 UnityEvent/Scripts/GameManager.cs:129)
UnityEngine.Events.InvokableCall.Invoke () (at <028e4d71153d4ed5ac6bee0dfc08aa3b>:0)
UnityEngine.Events.UnityEvent.Invoke () (at <028e4d71153d4ed5ac6bee0dfc08aa3b>:0)
GunEnemyController.Update () (at Assets/_4-2 UnityEvent/Scripts/GunEnemyController.cs:79)
```

この問題を調べて、エラーが起きないように、かつそこに書かれた処理が意図した通りに動くように修正せよ。また、何が原因なのか、どのように修正したのか説明せよ。

## 課題 2

初期状態では敵が GunManEnemyCenter オブジェクトの１体のみがアクティブになっている。敵がこの１体のみである場合は問題なくゲームが進められるが、GunManEnemyLeft, GunManEnemyRight オブジェクトをアクティブにして敵を３体にすると、スコアに表示される点数の値が正しくなくなる。（例：敵を撃つとスコアが減ることがある）

この問題を調べて、スコアに表示される点数が正しくなるように修正せよ。また、何が原因なのか、どのように修正したのか説明せよ。

## 課題 3

プレイヤーが発砲した時にカメラが揺れるようになっているが、これを **スクリプトを編集せずに** 敵に撃たれた時にもカメラが揺れるように変更せよ。

またどのようにそれを変更したのか説明せよ。

## 課題 4

以下の機能を追加せよ。

- 5000 点おきにライフが 1 増える。つまり、5000 点, 10000 点, 15000 点... を超えるたびにライフが 1 増える。
  - ライフが増えたら /Audio/1up を鳴らす

## 課題 5

以下の機能を追加せよ。

- シーンを実行後、クリックするまでゲームが始まらないようにする
    - クリックしたらゲームが始まることを画面に表示すること