# 今回のテーマ

- トラブルシューティング
- 機能を追加する

# 教材をセットアップする

1. 今回の教材では以下のアセットを使っているので、プロジェクトに（入っていなければ）追加する
   - [3D モデルのアセット](https://www.dropbox.com/s/36wtqffnks0fv3w/Lowpoly%20ninja.unitypackage?dl=1)
   - フォントのアセット [Free Pixel Font - Thaleah](https://assetstore.unity.com/packages/2d/fonts/free-pixel-font-thaleah-140059)
2. [CSharp1-4-1B.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-4-1B.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
   - 必要なパッケージ (Cinemachine, ProBuilder) は適宜インストールしてください
3. インポートしたシーン Assets/_4-1B Game Dev/ShootingGame を開いて実行する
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

# 課題

## 課題 1

シーンを実行すると、以下のエラーが記録される。

```
NullReferenceException: Object reference not set to an instance of an object
GameManager.Start () (at Assets/_4-1B Game Dev/Scripts/GameManager.cs:57)
```

また、攻撃を受ける度に以下のエラーが記録される。

```
NullReferenceException: Object reference not set to an instance of an object
GameManager.Hit () (at Assets/_4-1B Game Dev/Scripts/GameManager.cs:127)
UnityEngine.Events.InvokableCall.Invoke () (at <028e4d71153d4ed5ac6bee0dfc08aa3b>:0)
UnityEngine.Events.UnityEvent.Invoke () (at <028e4d71153d4ed5ac6bee0dfc08aa3b>:0)
GunEnemyController.Update () (at Assets/_4-1B Game Dev/Scripts/GunEnemyController.cs:79)
```

この問題を調べて、エラーが起きないように、かつそこに書かれた処理が意図した通りに動くように修正せよ。また、何が原因なのか、どのように修正したのか説明せよ。

## 課題 2

シーンを実行したらマウスカーソルが消えるように修正せよ。

## 課題 3

初期状態では敵が GunManEnemyCenter オブジェクトの１体のみがアクティブになっている。敵がこの１体のみである場合は問題なくゲームが進められるが、GunManEnemyLeft, GunManEnemyRight オブジェクトをアクティブにして敵を３体にすると、スコアに表示される点数の値が正しくなくなる。（例：敵を撃つとスコアが減ることがある）

この問題を調べて、スコアに表示される点数が正しくなるように修正せよ。また、何が原因なのか、どのように修正したのか説明せよ。

## 課題 4

プレイヤーが発砲した時にカメラが揺れるようになっているが、これを **スクリプトを編集せずに** 敵に撃たれた時にもカメラが揺れるように変更せよ。

またどのようにそれを変更したのか説明せよ。

## 課題 5

以下の機能を追加せよ。

- 5000 点おきにライフが 1 増える

## 課題 6

以下の機能を追加せよ。

- シーンを実行後、クリックするまでゲームが始まらないようにする
    - クリックしたらゲームが始まることを画面に表示すること
