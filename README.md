# KAKAMIGAHARA DIGITAL WORLD 3D V2.0
## EXTREME REALITY CHALLENGE · 上戸町

[探索する](https://mametank51-rgb.github.io/kakamigahara-digital-world-3d-v2/) · [比較・検証報告](REPORT.md) · [出典](DATA_SOURCES.md) · [コードと試験画像](Source.zip)

![実描画](preview.jpg)

屋根を選択すると出典と仮定、元写真と推定外形を表示。「写真比較」で分割線を動かし、拡大・移動できます。「探索」から歩行、自由飛行、道路、比較、建物、精度別表示、ツアーへ。点群は理由のみ表示。WASD 移動、Q/E 上下、Shift 加速、ドラッグで回転、ホイールで高度変更。スマートフォンは方向パッド・ピンチ。地図タップで移動。時刻ボタンに季節と画質、◉でUI切替。道路の↻で経路変更。ツアー中は画面タップで離脱。

国土地理院「全国最新写真（シームレス）」および総務省統計局「令和2年国勢調査」（e-Stat）を加工。© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · Microsoft · Mapzen / USGS · [利用条件](ATTRIBUTION.md)。独立した非公式の推定モデルです。実測高さなし。

### ローカル実行・公開

index.html のあるディレクトリで `python -m http.server 8000` を実行し http://localhost:8000/ を WebGL 2 と DecompressionStream 対応のブラウザで開きます。直接のファイル起動は非対応です。利用時の外部API、CDN、鍵は不要です。

GitHub で V1 とは別の公開リポジトリ kakamigahara-digital-world-3d-v2 を作り、配布ZIPを展開して index.html と同じ階層の全ファイルを main 直下に置きます。Source.zip は展開不要。Settings → Pages → Deploy from a branch → main → / (root) → Save。Actions の pages build and deployment が完了したら Visit site で確認します。所有者やリポジトリ名が異なる場合は冒頭のURLを変更してください。

### 再生成

Source.zip を別の空フォルダに展開。隣に v2/ を置き配布サイト一式を入れます。work/ の親で npm install three@0.180.0 esbuild@0.28.2。Python 3.12 で pip install shapely==2.2.0 pyshp==3.1.14 numpy==2.3.5 opencv-python-headless==5.1.0.95 playwright を実行。work/ で下記を順番に実行。curl、bash が必要です。

1. python inputs.py で V1 の6ファイルと e-Stat を取得。V1 ZIP を prev/ に展開しても可。
2. python photo.py で欠損タイルだけを順次取得。繰り返し取得は避けてください。原写真が更新された場合は目視で再照合するまで trace.py の座標を流用できません。
3. python fit.py と python pilot.py で pilot.png、sample.json、試作評価を確認。
4. python compile.py と python context.py で全域DB・周辺画像を再生成。bash build.sh で world.js を更新。
5. python test.py でローカル試験。Chrome の実行パスを環境に合わせて指定。既存の検証は Chrome Headless Shell 134.0.6998.35、Linux SwiftShader。

初期データは時点固定の配布物を推奨します。再取得元の更新で出力は変化します。
