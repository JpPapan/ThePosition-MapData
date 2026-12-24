# ThePosition – Map Data

PLANETco. が開発する Garmin Connect IQ 用オフライン地図アプリ **ThePosition** の地図データを公開します。

This repository contains map data prepared for ThePosition, an offline map application for Garmin Connect IQ. It does not contain the application source code.

## 出典 / Attribution

**© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)**

道路、陸地・海岸線、河川、湖沼・水域の元データは OpenStreetMap に由来します。日本周辺のデータを抽出し、用途に合わせて加工しています。

- OpenStreetMap: https://www.openstreetmap.org/copyright
- 陸地ポリゴン / Land polygons: https://osmdata.openstreetmap.de/data/land-polygons.html
- ライセンス / License: [Open Data Commons Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

## ファイル構成 / Files

| ファイル | 内容 |
| --- | --- |
| `Road/cache_mesh_pt.pkl` | 国道・主要道路の量子化メッシュと路線番号 |
| `Road/cache_mesh_mwy.pkl` | 高速道路の量子化メッシュと路線番号 |
| `Road/map_blocks.xml` | Garmin 用にパックした道路メッシュと路線番号 |
| `Geography/cache_land_jp.pkl` | 陸地・海岸線ポリゴン |
| `Geography/cache_water_polys_jp.pkl` | 湖沼・水域ポリゴン |
| `Geography/cache_rivers_jp.pkl` | 河川ライン |
| `LICENSE.txt` | ODbL 1.0 ライセンス全文 |

## 加工概要 / Processing

道路データは主要な道路種別を抽出し、線形の簡略化、メッシュ境界での分割、座標の量子化、路線番号の選別などを行っています。Garmin 用 XML の生成段階でさらに頂点や路線番号が省略される場合があります。

地形データは陸地・水域のポリゴンと河川のラインを抽出したものです。アプリではこれらを基に、地形表示用の2色PNGタイル（ズームレベル10、512×512px）を生成し、必要なタイルを収録しています。公開する地形キャッシュの範囲と、アプリに実際に採用したPNGタイルの範囲は必ずしも一致しません。

## データ形式 / Data formats

### 1. 道路キャッシュ（Python Pickle）

`cache_mesh_pt.pkl` と `cache_mesh_mwy.pkl` は Python の pickle 形式です。トップレベルは辞書です。

| キー | 型・内容 |
| --- | --- |
| `mesh_polys` | 辞書：メッシュキー `(m_lat, m_lon)` → 道路線のリスト |
| `mesh_labels` | 辞書：同じメッシュキー → 路線番号のリスト |
| `tile_px` | 生成時の基準タイルサイズ |
| `grid_zoom` | 生成時の基準ズームレベル |

- 道路線：`(rc, [(qx, qy), ...])`
- 路線番号：`(rc, ref, qx, qy)`
- `ref`：路線番号を表す文字列
- 道路種別コード `rc`：0 = 高速道路、1 = 主要道路、2 = 国道クラス

メッシュは緯度・経度ともに0.1度単位です。座標は0〜255の整数で表されます。xは東向き、yは北向きです。

緯度・経度に戻す式（単位：度）：

```text
latitude  = 0.1 * m_lat + 0.1 * qy / 255
longitude = 0.1 * m_lon + 0.1 * qx / 255
```

### 2. Garmin 用道路リソース（XML）

`map_blocks.xml` の各 `<string id="mb_{p_lat}_{p_lon}">...</string>` 要素には、Base64エンコードされた親ブロックが格納されています。

親ブロックは0.2度×0.2度（0.1度メッシュ2×2）です。デコード後の整数フィールドは符号なし、複数バイト整数はビッグエンディアンです。

**親ブロック**

| フィールド | バイト数 | 説明 |
| --- | ---: | --- |
| 子メッシュ数 | 1 | 格納された子メッシュの数 |
| 子メッシュインデックス | 1 | 0〜3 |
| オフセット | 2 | 親ブロック先頭からのバイト位置 |
| 長さ | 2 | 子メッシュのバイト長 |

子メッシュインデックス・オフセット・長さの5バイトの組が、子メッシュ数だけ続きます。その後に各子メッシュのデータ本体が続きます。

子メッシュインデックスを `i` とすると、メッシュキーは次の式で復元できます。

```text
m_lat = 2 * p_lat + floor(i / 2)
m_lon = 2 * p_lon + (i % 2)
```

**子メッシュ**

| フィールド | バイト数 | 説明 |
| --- | ---: | --- |
| 道路線数 | 2 | 道路線レコードの数 |
| 路線番号数 | 1 | 路線番号レコードの数 |

ヘッダーの後に道路線レコード、その後に路線番号レコードがそれぞれ指定数だけ続きます。

道路線レコード：

| フィールド | バイト数 |
| --- | ---: |
| 道路種別 rc | 1 |
| 頂点数 n | 1 |
| (qx, qy) の組 | 2 × n |

路線番号レコード：

| フィールド | バイト数 |
| --- | ---: |
| qx | 1 |
| qy | 1 |
| meta | 1 |
| 路線番号の文字列（ASCII） | meta & 0x3F |

`meta` の上位2ビットが道路種別（`rc = meta >> 6`）、下位6ビットが文字列長（`meta & 0x3F`）です。頂点とラベルの座標は前節の式で復元できます。

### 3. 地形キャッシュ（Python Pickle）

全ファイルに範囲を表す `bounds`（緯度最小、緯度最大、経度最小、経度最大の順）が含まれます。

| ファイル | キー | 内容 |
| --- | --- | --- |
| `cache_land_jp.pkl` | `polygons` | Shapely の Polygon オブジェクトのリスト |
| `cache_water_polys_jp.pkl` | `polygons` | Shapely の Polygon オブジェクトのリスト |
| `cache_rivers_jp.pkl` | `rivers` | 河川ごとの辞書のリスト |

ポリゴン頂点は（経度、緯度）の順です。河川の辞書には `id`（OSM way ID）、`name`（河川名）、`coords`（経度、緯度の組のリスト）が含まれます。座標系は WGS84（EPSG:4326）です。

読み込みには Python を使用します。ポリゴンの読み込みには Shapely が必要です。pickle は任意のコードを実行し得る形式のため、信頼できる配布元のファイルに限り読み込んでください。

## 利用条件 / License

このリポジトリの加工地図データは **Open Data Commons Open Database License (ODbL) 1.0** に基づいて提供します。ライセンスの全文は [LICENSE.txt](LICENSE.txt) を参照してください。

This map data is made available under the Open Data Commons Open Database License (ODbL) 1.0. © OpenStreetMap contributors. See [LICENSE.txt](LICENSE.txt) for the full license.

ThePosition 本体のソースコードおよび地図データ生成用プログラムは、このデータ配布の対象に含みません。

地図データは簡略化・選別されており、道路・水域の完全性、精度、最新性を保証するものではありません。
