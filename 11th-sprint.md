### 【:fish:マアジチェックツール作成スプリント】
**期間：2020.04.15 Wed. ~ 04.21 Tue. : net 4 days**  

目的：マアジ☑ツールを作成する。なぜならStockdbrで収集したデータが正しいことを保証するため、そして早く実務で使ってもらうため。

## スプリントゴール
**完成の定義 DoC**：以下のテストをパスすること。

```
expect_silent(summarise.maaji)

expect_silent(summarise.maaji(parse_legacy(dummy_excel)) #?

expect_silent(check.maaji)

expect_silent(check.maaji("excels/dummy_excel.xlsx"))


```


- スプリントバックログの詳細は[Sprint Board](https://github.com/JK-junkin/stockdbr/projects/8)へ。

#### 合意事項
- `feature`ブランチでのcommitは`dev`へのマージの時にGitHubでSquash and Mergeを選択する。
- 回帰テストやバイナリ生成（ビルド）を行う開発者（キュレータ）はNASのDocker環境下で作業すること。:arrow_right::house:の場合は手持ちのDocker環境下で行う。

#### Issueを立てる際のタスクリスト(例)
- [ ] :up: 変更するファイルを列挙 `file1, file2, file3, ...`  
- [ ] :white_check_mark: テスト追加・実行 `devtools::test()`  
- [ ] :rotating_light: lintrをかける： `lintr::lint("file_name")`  
- [ ] :label: linked pull requestのタグ  

## プランニング  
**所要時間：２時間１分**  

## レビュー  
**所要時間：--分**  
観点：出てきたプロダクトを客観的に診断  

## レトロスペクティブ
**所要時間：--分**  
観点：作業プロセスの見直しや新たなタスクの必要性などを議論  

#### Keep  
- １日の上限時間を守って作業する
- リソースが余ってれば、セルフアサインで、仕事を見つけて取り組む  

#### Problem  

#### Try  
- 新規にrdaを書き出すときはDocker@NASで作業する

## プランニング  
**所要時間：--分**  
:construction:[12th Sprint]()へ。  

