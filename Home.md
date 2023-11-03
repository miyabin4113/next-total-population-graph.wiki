# 仕様

- 都道府県にチェックを入れると、X軸:年、Y軸:人口数の折れ線グラフを表示する
- 「総人口」の他に「年少人口」「生産年齢人口」「老年人口」表示に切り替えることができる

## 環境

フレームワーク: Next.js（TypeScript + Sass環境）  
テスト: Jest + Testing Library  
グラフ: Highcharts  
コードフォーマッター: ESLint + Stylelint + Pretteir  

## 構成

![人口構成グラフ環境構成表](https://github.com/miyabin66/next-total-population-graph/assets/20416719/5b4733d6-c22e-44bc-a8b6-9a5f22301105)

## API構成

APIはRESASのAPIを使用している。  
ただし、X-API-KEYを隠蔽した状態でgetする必要があるのでNext.jsのAPI Routesをプロキシサーバーのような形で間に挟んでいる。　　

### 都道府県一覧
![都道府県一覧](https://github.com/miyabin66/next-total-population-graph/assets/20416719/ff493a0e-8eab-474d-b7d4-41ebd01384ce)

### 人口構成
![人口構成](https://github.com/miyabin66/next-total-population-graph/assets/20416719/9eaf6be5-526d-4e4f-96d7-edf21f3b4380)

## API routesで実装したAPI

API | パス
-- | --
都道府県一覧 | /api/prefectures
人口構成 | /api/population/composition/perYear

## RESAS-APIから使用しているAPI

API | ドキュメント
-- | --
都道府県一覧 | <https://opendata.resas-portal.go.jp/docs/api/v1/prefectures.html>
人口構成 | <https://opendata.resas-portal.go.jp/docs/api/v1/population/composition/perYear.html>