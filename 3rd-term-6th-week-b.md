# 今回のテーマ

- ゲームに機能を追加する

# 準備

1. ProBuilder, Cinemachine パッケージを使うため、プロジェクトに追加されていなければインストールする
2. [3D モデルのパッケージ](https://www.dropbox.com/s/36wtqffnks0fv3w/Lowpoly%20ninja.unitypackage?dl=1) と [CSharp1-3-6B.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-6B.unitypackage) をダウンロードして Unity のプロジェクトにインポートする
3. ActionGame シーンを起動し、正しく動くことを確認する

動作が確認出来たら、以下の課題に解答せよ。

# 課題

## 1 「2段ジャンプ」

以下の動画のように、キャラクターが「２段ジャンプ」できるようにプログラムを修正せよ。

![](https://user-images.githubusercontent.com/4126881/102695211-297d2a00-4269-11eb-967f-3d560ffaa7e6.gif)

- 修正が必要なスクリプトは PlayerController.cs のみである
- PlayerController のメンバ変数 m_maxJumpCount, m_jumpCount を使うこと
- m_jumpCount は着地するとリセットされ、ジャンプする度に 1 が加算されるように使う

## 2 敵をロックオンする

シーン内の "EnemyGenerator" オブジェクトを Active にすると、敵が出現する。手裏剣を当てると敵は消滅するが、手裏剣はプレイヤーの前方に発射されるため、狙いをつけるのが難しくプレイが快適ではない。

この問題を解決するために、以下の動画のように敵をロックオンして、ロックオンした敵に向かって手裏剣を投げるようにプログラムを修正せよ。

![](https://user-images.githubusercontent.com/4126881/102695215-2eda7480-4269-11eb-8be4-2ba0accdb65d.gif)

- 修正が必要なスクリプトは PlayerController.cs のみである
- EnemyDetector コンポーネントによりロックオンは行われているので、そちらに手裏剣を投げるように修正すればよい

## 3 スコアの機能を追加する

以下の機能を追加せよ。

- 画面にスコアを表示し、敵を倒したらスコアが増える

## 4 ライフの機能を追加する

以下の機能を追加せよ。

- 敵キャラクターに生命力 (life) の変数を持たせ、攻撃したら life を減らし、life が 0 になったら敵を消す

## 5 ライフゲージを追加する

以下の機能を追加せよ。

- 敵キャラクターにライフゲージの機能を追加し、ライフの残量が視覚的にわかるようにする
