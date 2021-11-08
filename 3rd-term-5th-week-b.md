# 今回のテーマ

- 値型と参照型
- out キーワードを使った関数呼び出し

# 参考資料

- 『独習 C#』
  - 2.2.1 データ型の分類 - 値型、参照型 
  - 3.2.1 値型／参照型による代入
  - 7.6.6 出力引数（out キーワード）
- [in／out／refパラメーター修飾子の違いとは？［C#］](

# 準備

[CSharp1-3-5B.unitypackage](https://github.com/dsuz/csharp-2021/raw/master/Files/CSharp1-3-5B.unitypackage) をダウンロードして Unity のプロジェクトにインポートする。インポートしたら、以下の問題に解答せよ。

# 課題

## 1 配列は値型か参照型か

以下を行って、「配列」が値をコピーするのか、参照をコピーするのかを調べよ

1. シーン "Reference" の Button を一つ複製する
2. Reference.cs に関数 Exercise01() を追加で定義する
3. 複製した Button をクリックしたら Exercise01() を呼ぶように設定する
4. Exercise01() の中で以下を行う
   - int[] arrayA を適当に初期化せよ（例: { 1, 2, 3, 4, 5 }）
   - arrayA を arrayB に代入せよ（arrayB も int[] であること）
   - arrayB の要素をいくつか別の要素に置き変えよ（例: 3 を 0 に置き換える）
   - arrayA, arrayB の要素を全て出力し、配列が値型か参照型か検討せよ
   - arrayB に別の配列を代入せよ（例: new int[] { 101, 102, 103 } を代入する）
   - arrayA, arrayB の要素を全て出力し、配列が値型か参照型か検討し、結論を導け

## 2 TryParse() メソッドを使う

Reference.Function07 メソッドなどを参考に float.TryParse() メソッドを使うコードを書け

## 3 Raycast を使う (1)

シーン "Reference" では Plane を左クリックすると RedCube オブジェクトが各 Plane の Pivot に 移動する。これに「右クリックしたらクリックした位置に RedCube オブジェクトが移動する」機能を追加せよ。

なお、以下の条件を満たすこと。

- Reference.Update() を修正して実現すること
- Ray がコライダーに当たった座標は [RaycastHit.point プロパティ](https://docs.unity3d.com/ja/2019.4/ScriptReference/RaycastHit-point.html) (Vector3) に格納されているので、それを使うこと

## 4 Raycast を使う (2)

シーン "Exercise4-2" を開き、挙動を以下の動画のように修正せよ。

![](https://user-images.githubusercontent.com/4126881/101989537-5d45d600-3ce4-11eb-8da8-0f5d7d8b183c.gif)

つまり、以下の条件を満たすように修正せよ。

- 砲台から出ている赤いレーザーが障害物に当たったら遮断され、突き抜けないようにする
- 左クリックした時の爆発が「レーザーと障害物が当たった座標」で起こるようにする

なお、以下の条件を満たすこと。

- Tank オブジェクトにアタッチされている TankController スクリプトコンポーネントのみを修正すること

ヒントは TankController のコメントを参照せよ。

# その他

out キーワードを使う場面は Physics.RayCast(), LineCast(), BoxCast(), BoxCastAll(), SphereCast() 等のレイキャスト系関数、int.TryParse() 等の TryParse() でよく使う。

他には [TryGetComponent](https://www.google.com/search?q=TryGetComponent) という関数もあります。
