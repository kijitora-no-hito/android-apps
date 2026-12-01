<p><img src="images/icon.png" width="96" alt="ジオラマメーカーのアイコン"></p>

# ジオラマメーカー

地図で選んだ範囲を、OpenStreetMap と国土地理院の空中写真・標高から、写実寄りの 3D ジオラマに組み立てて見て回るアプリ。自分で建物・橋・木を描き足したり、GLB / OBJ / STL / PLY に書き出したりできます。Windows 版もあります。

<p><img src="images/feature.png" width="720" alt="ジオラマメーカーの概要（東京駅の周り）"></p>

## ダウンロード

> **プレビュー版です。** Android 版は**実機での確認がまだです**（エミュレータでは確認しています）。Windows 版は実際の PC（Windows 11）で確認しています。不具合があれば [Issues](https://github.com/kijitora-no-hito/android-apps/issues) へお知らせください。

### [Android 版 APK をダウンロード（v0.2.0・2.2 MB）](https://github.com/kijitora-no-hito/android-apps/releases/download/dioramamaker-v0.2.0/dioramamaker-0.2.0-release.apk)

### [Windows 版インストーラをダウンロード（v0.2.0・57.2 MB）](https://github.com/kijitora-no-hito/android-apps/releases/download/dioramamaker-pc-v0.2.0/DioramaMaker-0.2.0-setup.exe)

[Windows 版のインストール不要の zip（v0.2.0・65.0 MB）](https://github.com/kijitora-no-hito/android-apps/releases/download/dioramamaker-pc-v0.2.0/DioramaMaker-0.2.0-win-x64.zip)

| 項目 | 内容 |
| --- | --- |
| バージョン | 0.2.0（2026-12-01・プレビュー） |
| ファイル（Android 版） | `dioramamaker-0.2.0-release.apk`（2,269,315 バイト） |
| SHA-256（Android 版） | `AEC3D4F90E1BB94EF0286272193FE73C1FA0733A7F84EAAAC44E5023007B5E04` |
| ファイル（Windows 版） | `DioramaMaker-0.2.0-setup.exe`（59,988,685 バイト） |
| SHA-256（Windows 版） | `AE28C9D8B337A29F0292693B4A22D8BB8015DE0A67B0CE4DBD0A7A343D5BBDD3` |
| ファイル（Windows 版 zip） | `DioramaMaker-0.2.0-win-x64.zip`（68,127,008 バイト） |
| SHA-256（Windows 版 zip） | `1443EFA330950AF0634813BBB02E8A70AEF34C9670513A6048527F9F8FFE81E3` |
| 対応 Android | 8.0 以上・OpenGL ES 3.0 が使える端末 |
| 対応 Windows | 10 / 11（64 bit）・OpenGL 3.3 が使える GPU（Java は同梱） |
| 権限 | インターネットだけ（地図・空中写真・標高・OpenStreetMap のデータの取得） |
| 価格 | 無料・広告なし・アプリ内課金なし・アカウント登録なし |

<p><img src="images/qr.png" width="140" alt="このページの QR コード"><br>PC で見ている方へ: スマホでこの QR を読み取ると、このページが開きます。</p>

## どんなアプリ？

### 地図から 3D ジオラマを作る

- 地図で場所を選び、一辺（250 m・500 m・1 km・2 km）と画質を決めて［この範囲で作る］。データの取得から 3D の組み立てまで、端末（PC）の中で行います。
- 地形は国土地理院の**標高**、地面の色は国土地理院の**シームレス空中写真**、建物・道路・線路・橋・高架・川・木・森は **OpenStreetMap** のデータから作ります。建物の高さや屋根の形は、データに無いときは推定です。
- 取得したデータは保存するので、同じ範囲を取り直しません。作成を途中で止めても続きから作れます。

### 見て回る

- ぐるっと回して見る「周回」、地面を歩く「歩行」、空を飛ぶ「飛行」。
- 時刻を動かすと太陽の向きと影が変わります。台座つきの模型の見た目、周辺の遠景も出せます。
- スクリーンショットには出典が入ります（Android 版は共有、Windows 版は「ピクチャ」の `DioramaMaker` に保存）。

### 自分で作る（0.2.0〜）

- 真上から見た地図に、**建物・橋／高架・木・並木・森・生け垣**を描いて 3D に反映できます。
- 建物は高さ（階数でも）・屋根の形（陸屋根・切妻・寄棟など）・用途・色、橋は種別・幅・路面の高さ、木は樹種・樹高・間隔を変えられます。重なる元の建物を置き換えることもできます。
- 取り消し・やり直し、複製、頂点の追加・移動ができます。

### 書き出し

- **GLB（glTF 2.0）・OBJ + MTL・STL（3D プリント向け）・PLY** に書き出せます。地形・建物・木・橋などの対象、範囲、地形の間引きを選べます。
- STL は出力の大きさ（100〜300 mm）・高さの強調・台座の厚みを選べます。
- 「自分で作った物だけ」を書き出すこともできます（STL では足もとの地面を板として付けて、そのまま 3D プリントできる形に）。

### Windows 版

- Android 版と同じ作り方・同じ機能です（一覧・作成・3D ビューア・自分で作る・書き出し）。マウスとキーボードで操作します。
- 画面は 2 つの窓です（操作パネルの窓と 3D の窓）。キー操作の一覧はアプリの中と、インストール先の `README.txt` にあります。

## スクリーンショット

<table>
<tr>
<td align="center"><img src="images/01-android-viewer.jpg" width="220" alt="3D ビューア（Android）"><br>3D ビューア</td>
<td align="center"><img src="images/02-android-area.jpg" width="220" alt="範囲を選ぶ（Android）"><br>範囲を選ぶ</td>
<td align="center"><img src="images/03-android-edit.jpg" width="220" alt="自分で作る（Android）"><br>自分で作る</td>
</tr>
<tr>
<td align="center"><img src="images/04-android-export.jpg" width="220" alt="書き出し（Android）"><br>書き出し</td>
<td align="center"><img src="images/05-android-list.jpg" width="220" alt="一覧（Android）"><br>一覧</td>
<td></td>
</tr>
</table>

Windows 版:

<p><img src="images/11-windows-viewer.jpg" width="720" alt="Windows 版の 3D ビューア"></p>
<p><img src="images/12-windows-edit.jpg" width="720" alt="Windows 版の自分で作る（建物の値）"></p>
<p><img src="images/13-windows-list.jpg" width="720" alt="Windows 版の一覧"></p>

画像はどれも東京駅の周りです。地図データ © OpenStreetMap contributors（ODbL）。空中写真・標高: 国土地理院（地理院タイル）を加工して作成。

## 出典と、書き出したデータを使うときの注意

- 建物・道路・水面・木などのデータ: **© OpenStreetMap contributors**（[Open Database License（ODbL）](https://www.openstreetmap.org/copyright)）。取得には Overpass API の公開サーバーを使っています。
- 地形・空中写真・範囲を選ぶ地図: **国土地理院**（[地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)。標高タイル・シームレス空中写真・淡色地図）。ジオラマは地理院タイルを**加工して作成**しています。
- 画面・スクリーンショット・書き出したファイル（GLB の著作権の欄・OBJ と PLY のコメント・STL の見出し）に出典を入れています。
- **書き出したモデルや画像を公開・配布するとき**は、「© OpenStreetMap contributors」と「国土地理院（地理院タイルを加工して作成）」の出典を、見る人に分かる所に書いてください。
  OpenStreetMap のデータから作ったモデルは ODbL の対象です。モデルをデータとして配布する場合は、ODbL へのリンク（https://www.openstreetmap.org/copyright）も添えてください。
  3D プリントした物を売るなど、物として配る場合も出典の表示が必要です。
- 国土地理院のデータを使った成果物の扱い（測量法の承認が要る場合があるかなど）は、使い方によって変わります。公開・販売するときは[国土地理院の利用手続のページ](https://www.gsi.go.jp/LAW/2930-index.html)を確かめてください。
- 建物の高さ・形は推定を含みます。実際の建物と違うことがあります。
- このアプリは国土地理院・OpenStreetMap 財団・Overpass API の運営者が作成・承認したものではありません。

## 権限と通信

- 権限は**インターネットだけ**です（位置情報・カメラ・ストレージの権限は使いません。書き出しの保存先は、その都度選びます）。
- 通信するのは、国土地理院のサーバー（cyberjapandata.gsi.go.jp）と Overpass API の公開サーバー（overpass-api.de、つながらないときは overpass.kumi.systems / overpass.private.coffee）だけです。送られるのは、選んだ範囲の場所（タイルの番号・緯度経度の四隅）を含む通常の HTTP のリクエストです。
- 作ったジオラマ・自分で描いた物・書き出したファイルはどこにも送りません。広告・アクセス解析・作者のサーバーはありません。
- 作るときの通信量は、一辺 500 m で数 MB、2 km で数十 MB ほどです（作成の画面に目安を出します）。Overpass API は混み合うことがあり、そのときは待ってから取り直します（数分かかることがあります）。

## 確認できている範囲（0.2.0）

- **Android 版**: エミュレータ（Android 15・x86_64）で、release ビルド（R8 で縮小した配布用の設定）の APK で 作成（東京駅 500 m）→ 3D ビューア（約 60 fps）→ 建物を描いて反映 → 書き出し（GLB）まで確認しました。**実機ではまだ確認していません**（端末によって表示の速さ・メモリの足りなさが違います）。
- **Windows 版**: Windows 11（AMD Radeon RX 6600M）で、作成・3D ビューア（75 fps）・自分で作る・書き出し（GLB / STL）を確認しました。ほかの GPU（特に Intel の内蔵 GPU）では未確認です。

## 既知の制限

- 日本国内向けです（地形・空中写真は国土地理院のデータなので、国外の範囲はうまく作れません）。
- 一辺 2 km・高精細はメモリと時間を使います。古い端末では 500 m〜1 km をおすすめします。
- OpenStreetMap にデータが少ない場所では、建物や木がまばらになります。
- 作成にはインターネットが必要です（作ったジオラマを見るだけならオフラインでも使えます）。

## インストール方法

### Android 版

1. このページをスマホのブラウザで開き、上の「Android 版 APK をダウンロード」を押します。
2. ダウンロードした APK を開きます。初回は「提供元不明のアプリ」のインストールを許可するよう求められるので、使っているブラウザ（またはファイルアプリ）に許可してください。
3. Google Play プロテクトが警告を出すことがあります。ストアを通さない APK では一般的に出る表示です。心配なときは上の SHA-256 と一致するか確かめてください。
4. アンインストールすると、端末内のジオラマは消えます（書き出したファイルは残ります）。

詳しい手順は[トップページ](../)の「インストール方法（共通）」にもあります。

### Windows 版

1. 上の「Windows 版インストーラをダウンロード」で `DioramaMaker-0.2.0-setup.exe` を保存して開き、案内に従って［次へ］→［インストール］。管理者の権限は要りません。
2. 「Windows によって PC が保護されました」と出たら **［詳細情報］→［実行］** を押してください（個人で配っているためコード署名をしていません）。
3. インストールしたくないときは zip を好きな場所に展開して、`DioramaMaker.exe` を起動してください（展開したフォルダの中のファイルはそのままにしておいてください）。
4. ジオラマは `%APPDATA%\DioramaMaker` に保存されます。更新は新しい setup.exe を開くだけで、ジオラマは残ります。アンインストールは「設定」→「アプリ」から（ジオラマを消すかどうか聞かれます）。

### 更新について

- 自動更新はありません。新しい版が出たら、このページから同じ手順で入れ直してください（上書きで、作ったジオラマは残ります）。
- このアプリは GitHub でのみ配布しています。

## プライバシーポリシー

[ジオラマメーカー プライバシーポリシー](https://kijitora-no-hito.github.io/android-apps/diorama_maker/privacy-policy.html)

---

[← アプリ一覧に戻る](../)
