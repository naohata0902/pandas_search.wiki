Welcome to the pandas_search wiki!

## How to use
`import pandas_search`

`ps = pandas_search(df)`  
`dfs = ps.search(key_word, search_area, target_area)`  
`info = ps.search(key_word, search_area, target_area, full_info=True)`  

* key_word: 探索する単語（正規表現も可能）
* search_area: 探索する領域
* target_area: 取得する相対領域
* dfs: 取得したデータフレームのリスト
* info: 取得しt全情報（探索単語、探索領域、取得領域、取得データ領域、取得データ）
> * info.condition.word
> * info.condition.search_area
> * info.condition.target_area
> * info.data.words
> * info.data.values

## 汎用関数
* dfs = ps.csearch(key_word, n_cols, target_area)
* dfs = ps.rsearch(key_word, n_rows, target_area)