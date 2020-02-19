## TOC
* [Overview](#overview)
  * [使用 Rec_logic 與 Rec API 溝通，設計推薦清單](#使用-rec_logic-與-rec-api-溝通設計推薦清單)
  * [Rec_logic 的成員 - 演算法 Alg 與 邏輯 Logic](#rec_logic-的成員---演算法-alg-與-邏輯-logic)
  * [一個 Rec_logic 範例](#一個-rec_logic-範例)
  * [Rec API 參考 Rec_logic 產生推薦項目的運作方式](#rec-api-參考-rec_logic-產生推薦項目的運作方式)

* [演算法 Alg](#演算法-alg)
  * [I2I_Model](#alg-i2i_model)
  * [C2I_Model](#alg-c2i_model)
  * [CP2I_Model](#alg-cp2i_model)
  * [U2I_Model](#alg-u2i_model)   

* [邏輯 Logic](#邏輯-logic)
  * [ClickStream](#logic-clickstream)
  * [CurrentItem](#logic-currentitem)
  * [WhiteCategory](#logic-whitecategory)
  * [FavorCategory](#logic-favorcategory)
  * [CurrentPosition](#logic-currentposition)
  * [GlobalTP](#logic-globaltp)
  * [Group_FavorCateg](#logic-group_favorcateg)
  * [FavoriteCategory](#logic-favoritecategory)

* [進階用法](#進階用法)
  * [Ensemble](#ensemble)
  * [Tag Re-Order](#tag-re-order)

* [補充說明](#補充說明)
  * [推薦項目數量加成機制](#推薦項目數量加成機制)
  * [VIG 隨機換位機制](#vig-隨機換位機制)


## Overview

### 使用 Rec_logic 與 Rec API 溝通，設計推薦清單
Rec_logic 是一種採用 JSON 格式的語法，用來與 Rec API 溝通，可透過修改 rec_logic 來設計推薦清單的內容。

### Rec_logic 的成員 - 演算法 Alg 與 邏輯 Logic
Rec_logic 的成員有 [演算法 Alg](#演算法-alg) 與 [邏輯 Logic](#邏輯-logic)。Alg 會根據演算法邏輯產生「演算法推薦項目 (rec_gids)」，Alg 提供了相關參數可做設定。Logic 可結合多個 Alg 依照特定推薦邏輯產生出「邏輯推薦項目 (rec_items)」，Logic 也提供了相關參數可做設定。<br/>
<br/>
一個 rec_logic 可同時使用多個 Logic，透過參數 'logic_list' 設定，每個 Logic 也可同時使用多個 Alg，透過參數 'alg_list' 設定，rec_logic 本身也提供了其他相關參數可做設定。<br/>
<br/>
![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/rec_logic_architecture.JPG)<br/>


### 一個 Rec_logic 範例
```
{
   "rec_logic":{
      "logic_list":[
         {
            "logic_name":"CurrentItem", ------------------------- (1)
            "alg_list":[
               {
                  "alg_name":"I2I_Model", ----------------------- (2)
                  "ref_model":"cooc_pn",
                  "random_by_vig":false ------------------------- (3)
               },
               {
                  "alg_name":"I2I_Model",
                  "ref_model":"content_i2i",
                  "random_by_vig":false
               },
               {
                  "alg_name":"C2I_Model",
                  "ref_model":"tp",
                  "is_random_by_vig":false
               },
               {
                  "alg_name":"CP2I_Model",
                  "ref_model":"tp",
                  "is_random_by_vig":false
               }
            ],
            "weight_of_alg_rec_gids_size":1.5, ------------------ (4)
            "sort_by_score":false
         },
         {
            "logic_name":"WhiteCategory",
            "weight_of_alg_rec_gids_size":1.5
         },
         {
            "logic_name":"GlobalTP"
         }
      ],
      "filter_out_non_repurchase_items": true ------------------- (5)
   }
}
```
(1) 選擇使用 Logic 'CurrentItem'<br/>
(2) 選擇使用 Alg 'I2I_Model'<br/>
(3) Alg 有相關參數可做調整<br/>
(4) Logic 有相關參數可做調整<br/>
(5) Rec_logic 有相關參數可做調整<br/>


### Rec API 參考 Rec_logic 產生推薦項目的運作方式
Rec API 會依照 logic_list 內 Logic 的順序，從第一個 Logic 開始使用，若已經產生出足夠的 rec_items，便會停止參考後續的 Logic。<br/>


## 演算法 Alg

Alg 會從後端資料庫讀取 model 資料，根據演算法邏輯產生 rec_gids，參考的 model 可從參數 'ref_model' 做設定，Alg 也提供了其他相關參數可做設定。<br/>

### Alg 'I2I_Model'

#### 演算法說明
參考 key 為 gid 且 value 為 gid list 的 model 產生 rec_gids，一個 model 包含多筆 model rules，資料範例如下：<br/>
```
redis-node-01:6379> scan 0 match *i2i* count 100
1) "666"
2)  1) "[\"com_mod_20200101\",\"i2i_test\",\"gid1\"]"
    2) "[\"com_mod_20200101\",\"i2i_test\",\"gid2\"]"
    3) "[\"com_mod_20200101\",\"i2i_test\",\"gid3\"]"
    4) "[\"com_mod_20200101\",\"i2i_test\",\"gid4\"]"
    5) "[\"com_mod_20200101\",\"i2i_test\",\"gid5\"]"
    6) "[\"com_mod_20200101\",\"i2i_test\",\"gid6\"]"
    7) "[\"com_mod_20200101\",\"i2i_test\",\"gid7\"]"
    8) "[\"com_mod_20200101\",\"i2i_test\",\"gid8\"]"
    9) "[\"com_mod_20200101\",\"i2i_test\",\"gid9\"]"
redis-node-01:6379>
```

一條 model rule 的資料範例如下：
```
redis-node-01:6379> lrange "[\"com_mod_20200101\",\"i2i_test\",\"gid3\"]" 0 -1
1) "{\"indicators_raw\": \"rec_gid31:94.9,rec_gid32:94.5,rec_gid33:94.4,rec_gid34:94.2\"}"
redis-node-01:6379>
```

#### 演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'I2I_Model' | String | V
ref_model | 參考的 model (model name) e.g. 'cooc_i2i' / 'content_i2i' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'C2I_Model'

#### 演算法說明
參考 key 為 category_code 且 value 為 gid list 的 model 產生 rec_gids，一個 model 包含多筆 model rules，資料範例如下：<br/>
```
redis-node-01:6379> scan 0 match *tp* count 100
1) "666"
2)  1) "[\"com_mod_20200101\",\"tp\",\"categ_code1\"]"
    2) "[\"com_mod_20200101\",\"tp\",\"categ_code2\"]"
    3) "[\"com_mod_20200101\",\"tp\",\"categ_code3\"]"
    4) "[\"com_mod_20200101\",\"tp\",\"categ_code4\"]"
    5) "[\"com_mod_20200101\",\"tp\",\"categ_code5\"]"
    6) "[\"com_mod_20200101\",\"tp\",\"categ_code6\"]"
    7) "[\"com_mod_20200101\",\"tp\",\"categ_code7\"]"
    8) "[\"com_mod_20200101\",\"tp\",\"categ_code8\"]"
    9) "[\"com_mod_20200101\",\"tp\",\"categ_code9\"]"
redis-node-01:6379>
```

一條 model rule 的資料範例如下：
```
redis-node-01:6379> lrange "[\"com_mod_20200101\",\"tp\",\"categ_code3\"]" 0 -1
1) "{\"indicators_raw\": \"rec_gid31:94.9,rec_gid32:94.5,rec_gid33:94.4,rec_gid34:94.2\"}"
redis-node-01:6379>
```

#### 演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'CP2I_Model' | String | V
ref_model | 參考的 model (model name) e.g. 'tp' / 'tpm' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'CP2I_Model'

#### 演算法說明
參考 key 為 category_code 且 value 為 gid list 的 model 產生 rec_gids，一個 model 包含多筆 model rules，資料範例如下：<br/>
```
redis-node-01:6379> scan 0 match *tp* count 100
1) "666"
2)  1) "[\"com_mod_20200101\",\"tp\",\"categ_code1\"]"
    2) "[\"com_mod_20200101\",\"tp\",\"categ_code2\"]"
    3) "[\"com_mod_20200101\",\"tp\",\"categ_code3\"]"
    4) "[\"com_mod_20200101\",\"tp\",\"categ_code4\"]"
    5) "[\"com_mod_20200101\",\"tp\",\"categ_code5\"]"
    6) "[\"com_mod_20200101\",\"tp\",\"categ_code6\"]"
    7) "[\"com_mod_20200101\",\"tp\",\"categ_code7\"]"
    8) "[\"com_mod_20200101\",\"tp\",\"categ_code8\"]"
    9) "[\"com_mod_20200101\",\"tp\",\"categ_code9\"]"
redis-node-01:6379>
```

一條 model rule 的資料範例如下：
```
redis-node-01:6379> lrange "[\"com_mod_20200101\",\"tp\",\"categ_code3\"]" 0 -1
1) "{\"indicators_raw\": \"rec_gid31:94.9,rec_gid32:94.5,rec_gid33:94.4,rec_gid34:94.2\"}"
redis-node-01:6379>
```

#### 演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'CP2I_Model' | String | V
ref_model | 參考的 model (model name) e.g. 'tp' / 'tpm' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'U2I_Model'

#### 演算法說明
參考 key 為 uid 且 value 為 gid list 的 model 產生推薦項目，一個 model 包含多筆 model rules，資料範例如下：<br/>
```
redis-node-01:6379> scan 0 match *u2i_test* count 100
1) "666"
2)  1) "[\"com_mod_20200101\",\"u2i_test\",\"uid1\"]"
    2) "[\"com_mod_20200101\",\"u2i_test\",\"uid2\"]"
    3) "[\"com_mod_20200101\",\"u2i_test\",\"uid3\"]"
    4) "[\"com_mod_20200101\",\"u2i_test\",\"uid4\"]"
    5) "[\"com_mod_20200101\",\"u2i_test\",\"uid5\"]"
    6) "[\"com_mod_20200101\",\"u2i_test\",\"uid6\"]"
    7) "[\"com_mod_20200101\",\"u2i_test\",\"uid7\"]"
    8) "[\"com_mod_20200101\",\"u2i_test\",\"uid8\"]"
    9) "[\"com_mod_20200101\",\"u2i_test\",\"uid9\"]"
redis-node-01:6379>
```

一條 model rule 的資料範例如下：
```
redis-node-01:6379> lrange "[\"com_mod_20200101\",\"u2i_test\",\"uid3\"]" 0 -1
1) "{\"indicators_raw\": \"rec_gid31:94.9,rec_gid32:94.5,rec_gid33:94.4,rec_gid34:94.2\"}"
redis-node-01:6379>
```

#### 演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'U2I_Model' | String | V
ref_model | 參考的 model (model name) e.g. 'uuu_i2i' / 'uuu_i2i' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 



## 邏輯 Logic
Logic 可結合多個 Alg 依照特定推薦邏輯產生出 rec_items，可透過參數 'alg_list' 設定要使用的 Alg，Logic 也提供了其他相關參數可做設定。<br/>

### Logic 'ClickStream'

#### 邏輯說明
參考使用者的線上瀏覽歷程產生 rec_items，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。<br/>
<br/>
歷程取得的方式是根據 Rec API 參數傳入之 ven_guid 或 uid，透過 User Alignment 得到 user 的跨裝置瀏覽歷程，每個 uid 最多參考近 6 個 ven_guid，每個 ven_guid 最多參考近 61 個歷程，這些歷程會被存在「歷程池(cs_pool)」中，依時間由新到舊排列，最新的歷程會被放在第一個，ClickStream 會從歷程池中取得「參考歷程(ref_cs)」用來產生推薦清單，由第一個歷程開始使用。<br/>
<br/>
ClickStream 產生推薦清單的方式以下圖為例，假設 topk 設為 8，參考歷程(ref_cs)的數量為 2，每個 Alg 會同時參考 2 個歷程，採平均分配的方式決定每個歷程參考的 rec_gids 數量，即 8 / 2 = 4 (無條件進位取 4)，每個歷程最多會採用 4 個 rec_gids，Alg1 因為只能產生 7 個 rec_gids，不足 8 個，以同樣方式繼續使用 Alg2 產生 rec_gids，最後會被推薦出來的 rec_items 會有 8 個 (topk = 8)，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid14、rec_gid21、rec_gid22、rec_gid23 及 rec_gid31。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example6.JPG)<br/>


#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'ClickStream' | String | V
alg_list | 使用的 [Alg](#alg)，由第一個開始使用 | List<Object> | V | 
random_cs_pool_order | 是否隨機排序歷程池(cs_pool)中的歷程<br/>預設值為 false | boolean | 
num_of_ref_cs | 參考歷程(ref_cs)的數量<br/>預設值為 5 | int |
random_ref_cs_order | 是否隨機排序參考歷程(ref_cs)<br/>預設值為 true | boolean | 
append_user_prefer_goods_to_ref_cs | 是否將 user_prefer_goods 放在參考歷程(ref_cs)的後面<br/>預設值為 false | boolean | 
num_of_ref_user_prefer_goods | 參考 user_prefer_goods 的數量<br/>預設值為 5 | int | 
append_cartadd_goods_to_ref_cs | 是否將 cartadd_goods 放在參考歷程(ref_cs)的後面<br/>預設值為 false | boolean | 
num_of_ref_cartadd_goods | 參考 cartadd_goods 的數量<br/>預設值為 5 | int | 
cs_must_in_current_categ_code | 參考的歷程是否必須隸屬於 category_code 下 (通常用於分類頁推薦)<br/>預設值為 false | boolean | 
insert_cs_item_to_rec_items_first | 是否將歷程本身(CS_ITEM)加入到推薦清單<br/>預設值為 true | boolean | 
weight_of_alg_rec_gids_size | 調整演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 
use_all_alg_rec_gids | 是否參考演算法的所有推薦項目，通常用於 [Ensemble](#ensemble)。若設定為 false，當目標推薦個數足夠便停止參考後續 rec_gids，目標推薦個數 = weight_of_alg_rec_gids_size * topk<br/>預設值為 false | boolean | 
max_size_of_rec_item_per_op | 限制每個歷程參考每個演算法可推薦出的商品個數<br/>預設值為 Integer.MAX_VALUE | int | 
group_category_code_le | 參考第幾層的 category_code 進行 grouping<br/>預設值為 "" (表示不做 grouping) | String | 
max_size_of_rec_item_per_group | 限制每個 group 的商品數<br/>預設值為 Integer.MAX_VALUE | int | 
add_key_tag_list_score | 是否要將 key tag score 加到原有 score，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
key_tag_list_score_weight | key tag score 權重<br/>預設值為 100 | double |  
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 


### Logic 'CurrentItem'

#### 邏輯說明
參考目前頁面的資訊產生推薦項目，可透過參數 gid、categ_code、uid 或 key_tag_list 傳入，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。<br/>
<br/>
邏輯參考 Alg 的方式以下圖為例，topk 設為 10，參考 Rec API 傳入之參數(例如，gid 或是 categ_code)，使用 Alg1 產生 10 個 rec_gids (實際 model rules 只有 4 個)，若不足 10 個 rec_gids，再使用 Alg2 產生 10 個 rec_gids (實際 model rules 只有 4 個)，若再不足 10 個 rec_gids，將再使用 Alg3 產生 10 個 rec_gids (實際 model rules 只有 4 個)，最後會被推薦出來的 rec_items 會有 10 個 (topk = 10)，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid14、rec_gid21、rec_gid22、rec_gid23、rec_gid24、rec_gid31 及 rec_gid32。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example5.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'CurrentItem' | String | V
alg_list | [Alg](#alg) array | List<Object> | V | 
use_all_alg_rec_gids | 是否參考 model 的所有推薦項目 (false為當「目標推薦個數足夠」即停止，目標推薦個數 = weight_of_alg_rec_gids_size * topk)<br/>預設值為 false | boolean | 
weight_of_alg_rec_gids_size | 調整演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 
add_key_tag_list_score | 是否要將 key tag score 加到原有 score，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
key_tag_list_score_weight | key tag score 權重<br/>預設值為 100  | double |  
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 


### Logic 'CurrentPosition'

#### 邏輯說明
參考目前頁面的資訊產生 rec_items，可透過 Rec API 參數 f_categ_info、w_categ_info 或 ref_info 傳入，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。<br/>
<br/>
歷程取得的方式是根據 Rec API 參數傳入之 ven_guid 或 uid，透過 User Alignment 得到 user 的跨裝置瀏覽歷程，每個 uid 最多參考近 6 個 ven_guid，每個 ven_guid 最多參考近 61 個歷程，這些歷程會被存在歷程池(cs_pool)供推薦使用。<br/>
<br/>
邏輯參考 Alg 的方式以下圖為例，topk 設為 10，從歷程池參考的歷程數量為 3，使用了 3 個 Alg，採平均分配的方式決定每個 Alg 參考的 rec_gids 數量，即 10 / 3 = 3.33 (無條件進位取 4)，每個 Alg 會參考 4 個 rec_gids，最後會被推薦出來的 rec_items 會有 10 個 (topk = 10)，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid14、rec_gid21、rec_gid22、rec_gid23、rec_gid24、rec_gid31 及 rec_gid32。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example8.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'CurrentPosition' | String | V
alg_list | [Alg](#alg) array | List<Object> | V | 
ref_from | 參考來源，可設定為 f_categ_info、w_categ_info 或 ref_info<br/>預設值為 "ref_info" | String | 
num_of_ref_info_item | 參考 ref_info 項目的數量<br/>預設值為 Integer.MAX_VALUE | int | 
random_ref_info_item_order | 隨機或依排列順序選取 ref_info 項目，true 為隨機<br/>預設值為 true | boolean | 
max_size_of_rec_item_per_alg | 限制每個演算法可推薦出的商品個數<br/>預設值為 Integer.MAX_VALUE | int | 
weight_of_topk | 調整演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 

### Logic 'GlobalTP'

#### 邏輯說明
參考全站熱門商品產生推薦項目。<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'GlobalTP' | String | V


### Logic 'Group_FavorCateg'

#### 邏輯說明
參考使用者的線上歷程產生樓層推薦，樓層推薦包含樓層的排序及各樓層的推薦商品。樓層的排序會參考使用者的短期歷程(近15步商品頁及分類頁)及長期歷程(歷程資料庫中的所有歷程)進行統整，將使用者最常瀏覽的類別排到樓層的最上方。各樓層的推薦商品會推薦樓層下類別的 Top-Popular 商品。....首頁樓層只講用歷程來產生推薦，不講 group_sort & feat_rank<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'Group_FavorCateg' | String | V
group_category_le | 統計樓層偏好類別的 le<br/>預設值為 "3" | String |


### Logic 'WhiteCategory'

#### 邏輯說明
參考參數傳入之 w_categ_info 產生推薦項目。<br/>
參考使用者的線上瀏覽歷程產生 rec_items，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。<br/>
<br/>
歷程取得的方式是根據 Rec API 參數傳入之 ven_guid 或 uid，透過 User Alignment 得到 user 的跨裝置瀏覽歷程，每個 uid 最多參考近 6 個 ven_guid，每個 ven_guid 最多參考近 61 個歷程，這些歷程會被存在歷程池(cs_pool)供推薦使用。<br/>
<br/>
邏輯參考 Alg 的方式以下圖為例，topk 設為 10，從歷程池參考的歷程數量為 3，使用了 3 個 Alg，採平均分配的方式決定每個 Alg 參考的 rec_gids 數量，即 10 / 3 = 3.33 (無條件進位取 4)，每個 Alg 會參考 4 個 rec_gids，最後會被推薦出來的 rec_items 會有 10 個 (topk = 10)，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid14、rec_gid21、rec_gid22、rec_gid23、rec_gid24、rec_gid31 及 rec_gid32。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example7.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'WhiteCategory' | String | V
weight_of_alg_rec_gids_size | 調整演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 


### Logic 'FavorCategory'

#### 邏輯說明
參考傳入參數 f_categ_info 產生推薦項目。<br/>
參考使用者的線上瀏覽歷程產生 rec_items，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。<br/>
<br/>
歷程取得的方式是根據 Rec API 參數傳入之 ven_guid 或 uid，透過 User Alignment 得到 user 的跨裝置瀏覽歷程，每個 uid 最多參考近 6 個 ven_guid，每個 ven_guid 最多參考近 61 個歷程，這些歷程會被存在歷程池(cs_pool)供推薦使用。<br/>
<br/>
邏輯參考 Alg 的方式以下圖為例，topk 設為 10，從歷程池參考的歷程數量為 3，使用了 3 個 Alg，採平均分配的方式決定每個 Alg 參考的 rec_gids 數量，即 10 / 3 = 3.33 (無條件進位取 4)，每個 Alg 會參考 4 個 rec_gids，最後會被推薦出來的 rec_items 會有 10 個 (topk = 10)，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid14、rec_gid21、rec_gid22、rec_gid23、rec_gid24、rec_gid31 及 rec_gid32。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example9.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'FavorCategory' | String | V
alg_list | [Alg](#alg) array | List<Object> | V | 
num_of_ref_fc | 參考偏好類別數量<br/>預設值為 Integer.MAX_VALUE | int |
random_fc_order | 隨機或依排順序選取偏好類別，true 為隨機<br/>預設值為 true | boolean | 
weight_of_alg_rec_gids_size | 調整演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 
max_size_of_rec_item_per_fc | 限制每個演算法可推薦出的商品個數 (Y2)，因此每個歷程推薦的商品個數為 min(Y1, Y2)。(目前沒有設)<br/>預設值為 Integer.MAX_VALUE | int | 


### Logic 'FavoriteCategory'

#### 邏輯說明
參考使用者的線上歷程推薦偏好類別。<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'FavoriteCategory' | String | V
alg_list | [Alg](#alg) array | List<Object> | V | 
category_le | 統計第幾層的偏好類別<br/>預設值為 "4" | String |




### 進階用法

#### Ensemble
結合多個 model 的分數，將分數較高的推薦項目往前排，示範的 rec_logic 如下：
```
{
   "rec_logic":{
      "logic_list":[
         {
            "logic_name":"CurrentItem", ------------------------- (1)
            "alg_list":[
               {
                  "alg_name":"I2I_Model", ----------------------- (2)
                  "ref_model":"cooc_pn", ------------------------ (3)
                  "weight":1, ----------------------------------- (4)
                  "random_by_vig":false
               },
               {
                  "alg_name":"C2I_Model", ----------------------- (5)
                  "ref_model":"tp", ----------------------------- (6)
                  "weight":1,
                  "is_random_by_vig":false
               }
            ],
            "use_all_alg_rec_gids":true, ------------------------ (7)
            "weight_of_alg_rec_gids_size":15, ------------------- (8)
            "sort_by_score":false ------------------------------- (9)
         },
         {
            "logic_name":"WhiteCategory",
            "weight_of_alg_rec_gids_size":1.5
         },
         {
            "logic_name":"GlobalTP"
         }
      ]
   }
}
```
(1) 選擇使用 Logic 'CurrentItem'<br/>
(2) 選擇使用 Alg 'I2I_Model'<br/>
(4) 關聯到後端資料庫的 'cooc_pn' model，從 'ref_model' 參數做設定<br/>
(4) Alg 有相關參數可做調整<br/>
(5) Logic 有相關參數可做調整<br/>
(6) Rec_logic 有相關參數可做調整<br/>
(7) use_all_alg_rec_gids 須設定為 true，參考演算法的所有推薦項目，不會因為邏輯推薦項目(rec_items)數量已滿足 topk 而停止參考後續的演算法推薦項目，如此可以讓所有演算法項目都拿進來做 ensemble<br/>

#### Tag Re-Order
參考 Tag 的分數，將分數較高的推薦項目往前排，示範的 rec_logic 如下：
```
{
   "rec_logic":{
      "filter_out_last_7_day_bought_items":false,
      "filter_out_last_60_unfav_items":false,
      "logic_list":[
         {
            "sort_by_score":true,
            "logic_name":"ClickStream",
            "num_of_ref_cs":8,
            "alg_list":[
               {
                  "model_type":"cooc_pn",
                  "weight":1,
                  "alg_name":"I2I_Model"
               },
               {
                  "model_type":"tp",
                  "weight":1,
                  "alg_name":"C2I_Model"
               },
               {
                  "model_type":"tp",
                  "weight":1,
                  "alg_name":"CP2I_Model"
               }
            ],
            "weight_of_alg_rec_gids_size":15,
            "insert_cs_item_to_rec_items_first":true,
            "cs_must_in_current_categ_code":false,
            "random_cs_pool_order":true,
            "use_all_alg_rec_gids":true,
            "group_category_code_le":"3",
            "max_size_of_rec_item_per_group":5,
            "random_ref_cs_order":false
         },
         {
            "logic_name":"WhiteCategory",
            "weight_of_alg_rec_gids_size":1.5
         },
         {
            "logic_name":"GlobalTP"
         }
      ],
      "filter_out_non_repurchase_items":true
   }
}
```



## 補充說明

### 推薦項目數量權重調整機制
有些原因會造成 model 的推薦項目無法被使用，例如 availability 被設定為 0 或是推薦項目不存在於 goods 資料表，可以用參數 'weight_of_topk' 或 'weight_of_alg_rec_gids_size' 加大參考推薦項目數量，解決用來參考的 rec_gids 不足的問題。<br/>
<br/>
以下圖為例，topk 設為 10，weight_of_topk (或 weight_of_alg_rec_gids_size) 設為 1.5，且 rec_gid13 及 rec_gid21 無法被使用，topk * weight_of_topk = 8 * 1.5 = 12，加大後的 topk 數量 / 參考的 model 數量 = 12 / 3 = 4 (無條件進位取 4)，每個 model 會撈 4 個 rec_gids，最後會被推薦出來的 rec_items 會有 10 個 (topk = 10)，依序為 rec_gid11、rec_gid12、rec_gid14、rec_gid22、rec_gid23、rec_gid24、rec_gid31、rec_gid32、rec_gid33 及 rec_gid34。

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example10.JPG)

use_all_alg_rec_gids use_all_alg_rec_gids use_all_alg_rec_gids use_all_alg_rec_gids 

### VIG 隨機換位機制
VIG 是指 Very Important Good，VIG 隨機換位機制會隨機調整 model 推薦項目的順序，若商品是 VIG，會有 80% 機率被重新排列到 model 的前面，而非 VIG 只有 20% 的機率。<br/>


<br/>
<br/>
TODO: <br/>
1. 參數名稱 -> 邏輯參數名稱<br/>
2. 傳入參數 -> rec api 傳入參數<br/>
3. 用實際例子當例子<br/>
...<br/>
