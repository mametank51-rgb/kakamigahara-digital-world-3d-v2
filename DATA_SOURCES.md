# 上戸町のデータ調査と加工記録

2026-12-14に初回調査、2026-12-15 JSTに入力を再展開・再取得。採用元は無料。未確認の撮影日、測量精度、料金、容量は不明と扱う。転用の際は各権利者の条件を保持する。

|資料|範囲・属性・時期・容量|取り扱い|
|---|---|---|
|[国土地理院 全国最新写真（シームレス）](https://maps.gsi.go.jp/development/ichiran.html#seamlessphoto)|z18、X230717–230727、Y103488–103497、110枚、結合2816×2560、WebP約2.1MiB。中心換算0.487m/画素。撮影日・原解像度・位置精度不明|[利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)・[申請要否](https://www.gsi.go.jp/common/000223838.pdf)の空中写真区分に基づき出典と加工を明示。写真を再投影せず結合し色・輪郭抽出、WebP化。標準地図や基盤地図等は未収録|
|[総務省統計局 e-Stat](https://www.e-stat.go.jp/gis/statmap-search/data?dlserveyId=A002005212020&code=21213&coordSys=1&format=shape&downloadType=5)|令和2年国勢調査、各務原市、約260KiB ZIP、JGD2000経緯度、21213216001〜005と007|[規約](https://www.e-stat.go.jp/terms-of-use)に従い出典と加工を表示。[境界注意事項](https://www.e-stat.go.jp/pdf/gis/notes/00200521.pdf)。法的町界や筆界ではない|
|[V1データ](https://github.com/mametank51-rgb/kakamigahara-digital-world-3d)|OSM中部 2026-12-13T21:20:59Z、Microsoft Japan 133002030、Mapzen USGS。高さ25m格子。V1配布ZIP約18MB|V1入力元URLとハッシュは DATA_PROVENANCE.json。道路、河川、建物を抽出。元の推定高さは破棄。ODbL、CDLA、標高出典は ATTRIBUTION.md。派生DBを無償提供|
|[県3次元地形](https://gifu-opendata.pref.gifu.lg.jp/dataset/c11519-005)・[県案内](https://www.pref.gifu.lg.jp/page/449150.html)・[GIS](https://gis-gifu.jp/gifu/Map?mid=7)|森林・山地中心。案内上0.5m格子、オリジナルTXTは平均約900MB、最大約5GB規模。上戸町該当図郭の有効点・測量年度・密度・全域網羅は未確認|目録と個別の非営利条件、公共測量成果の複製・使用承認を別に扱う。未収録とは断定しない。点群をダウンロード・再配布していない|
|[第10回都市計画基礎調査](https://gifu-opendata.pref.gifu.lg.jp/dataset/c11654-089)|令和4年度、各務原市、建物用途・面積等。確認したC04は地域別集計|[県利用条件](https://www.pref.gifu.lg.jp/page/75247.html)と同梱注意事項を確認。個別住宅と対応できず建物属性への配賦・再配布なし|
|[PLATEAU](https://www.mlit.go.jp/plateau/open-data/)・[国土数値情報](https://nlftp.mlit.go.jp/ksj/)・[基盤地図](https://www.gsi.go.jp/kiban/)|各務原市の使用可能な詳細3Dは確認できず。地図外周線・1/5m標高は未取得|利用手続と精度が確認できる範囲に限定。旧写真、地上画像、DSM・DTM対、農地筆ポリゴン、実測水路も未採用。Google系素材不使用|

GSI は国土地理院、MS は Microsoft、OSM は OpenStreetMap。元データの時点差、投影誤差、航空写真の倒れ込み、樹木遮蔽、影、白飛びがある。モデルは現況の住所・敷地・居住情報を表さない。
