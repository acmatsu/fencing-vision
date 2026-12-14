# フェンシング姿勢ビューア

カメラ映像に骨格を重ねて表示するブラウザアプリです。動きの速さで骨格の色が変わり、剣先のマーカー追跡と録画もできます。

## 使い方

1. Safari（PC は Chrome / Edge）で https://acmatsu.github.io/fencing-vision/ を開く
2. 「開始」を押して、カメラの使用を許可する
3. 録画するときは「録画」を押す（5秒後に開始）。止めたら「保存」で端末に保存する

## データの扱い

- カメラ映像はブラウザの中で処理し、外部に送信しません。
- 録画は「保存」を押したときだけ、端末にファイルとして保存されます。
- 表示の設定（色のスケール、左右反転、剣先の色など）は、このブラウザの中に保存されます。
- 起動時に、次の外部サーバーからライブラリとモデルを読み込みます：cdn.jsdelivr.net、tfhub.dev（Google）、storage.googleapis.com（BlazePose を選んだとき）。

## 使用しているライブラリ

- TensorFlow.js、@tensorflow-models/pose-detection（MoveNet）：Apache License 2.0
- MediaPipe Tasks Vision（BlazePose）：Apache License 2.0

## 免責

無保証です。使用は自己責任でお願いします。
