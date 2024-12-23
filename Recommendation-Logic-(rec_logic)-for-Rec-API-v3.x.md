## TOC
* [Overview](#overview)
  * [Rec_logic 及其成員](#rec_logic-及其成員)
  * [一個 Rec_logic 範例](#一個-rec_logic-範例)
  * [Rec API 參考 Rec_logic 產生推薦項目的運作方式](#rec-api-參考-rec_logic-產生推薦項目的運作方式)

* [模型演算法 Alg](#模型演算法-alg)
  * [I2I_Model](#alg-i2i_model)
  * [C2I_Model](#alg-c2i_model)
  * [CP2I_Model](#alg-cp2i_model)
  * [U2I_Model](#alg-u2i_model)
  * [T2I_Model](#alg-t2i_model)

* [邏輯 Logic](#邏輯-logic)
  * [CurrentItem](#logic-currentitem)
  * [ClickStream](#logic-clickstream)
  * [CurrentPosition](#logic-currentposition)
  * [GlobalTP](#logic-globaltp)
  * [TagList](#logic-taglist)
  * [Group_FavorCateg](#logic-group_favorcateg)
  * [FavoriteCategory](#logic-favoritecategory)
  * [GetItems_ESL2BoolQS](#logic-getitems_esl2boolqs)

* [進階用法](#進階用法)
  * [Ensemble](#ensemble)
  * [Tag Re-Order](#tag-re-order)

* [補充說明](#補充說明)
  * [推薦項目數量權重調整機制](#推薦項目數量權重調整機制)
  * [VIG 隨機換位機制](#vig-隨機換位機制)


## Overview

### Rec_logic 及其成員
Rec_logic 是一個 [Rec API](https://github.com/VenRaaS/venraas-user-guide/wiki/Recommendation-Request-(Rec-API)) 的傳入參數，語法採用 JSON 格式，用來與 Rec API 溝通，可透過修改 rec_logic 來設計推薦清單的內容。<br/>
<br/>
Rec_logic 的成員有 [模型演算法 Alg](#模型演算法-alg) 跟 [邏輯 Logic](#邏輯-logic)，Rec_logic、Alg 跟 Logic 都提供了相關參數可做設定。Alg 會根據模型演算法產生「模型演算法推薦項目 (rec_gids)」，Logic 可結合多個 Alg 依照特定推薦邏輯產生出「邏輯推薦項目 (rec_items)」，一個 rec_logic 可同時使用多個 Logic，從參數 'logic_list' 做設定，每個 Logic 也可同時使用多個 Alg，從參數 'alg_list' 做設定。<br/>
<br/>
![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/rec_logic_architecture.JPG)<br/>

#### Rec_logic 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_list | 使用的 [邏輯 Logic](#邏輯-logic) 清單 | List<Object> | V | 
filter_out_non_repurchase_items | 是否過濾掉 user 已買過且一段時間內不會重複購買的推薦項目<br/>預設值為 false | boolean | 
repurchase_items_consider_category_le | 過濾不會重複購買推薦項目時，參考的類別階層(category_le)<br/>預設值為 "3" | String | 
repurchase_items_also_consider_ref_info | 過濾不會重複購買推薦項目時，是否也考慮 Rec API 傳入之 ref_info<br/>預設值為 false | boolean | 
filter_out_last_60_unfav_items | 是否過濾近 60 個 [unfavadd](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-action) 商品<br/>預設值為 false | boolean | 
detect_goods_name_key_tag_list_by_click_stream | 是否從瀏覽歷程偵測 user 的歷程 key_tag 並加到 rescore_tag list，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
detect_goods_name_key_tag_list_ref_cs_num | 偵測歷程 key_tag 的歷程參考數量<br/>預設值為 5，通常用於 [Tag Re-Order](#tag-re-order) | int | 
goods_name_key_tag_list_min_sup | 偵測歷程 key_tag 的 min support，min support 越大，產生的 key_tag 會越少但越精準<br/>預設值為 0.6，通常用於 [Tag Re-Order](#tag-re-order) | double | 
add_current_item_tag_list_to_rescore_tag_list | 是否將當下 item 的 tag 加到 rescore_tag list，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
add_current_user_tag_list_to_rescore_tag_list | 是否將當下 user 的 tag 加到 rescore_tag list，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
show_all_rescore_tag_list | 是否呈現所有 rescore_tag list，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 false | boolean | 


### 一個 Rec_logic 範例
```
{
   "rec_logic":{
      "logic_list":[ -------------------------------------------- (1)
         {
            "logic_name":"CurrentItem", ------------------------- (2)
            "alg_list":[ ---------------------------------------- (3)
               {
                  "alg_name":"I2I_Model", ----------------------- (4)
                  "ref_model":"cvpn_i2i",
                  "random_by_vig":false ------------------------- (5)
               },
               {
                  "alg_name":"I2I_Model",
                  "ref_model":"content_i2i",
                  "random_by_vig":false
               },
               {
                  "alg_name":"C2I_Model",
                  "ref_model":"tp",
                  "random_by_vig":false
               },
               {
                  "alg_name":"CP2I_Model",
                  "ref_model":"tp",
                  "random_by_vig":false
               }
            ],
            "weight_of_alg_rec_gids_size":1.5, ------------------ (6)
            "sort_by_score":false
         },
         {
            "logic_name":"GlobalTP"
         }
      ],
      "random_by_vig": true ------------------------------------- (7)
   }
}
```
(1) 透過 'logic_list' 設定要使用的 Logic，此 rec_logic 會依序使用 CurrentItem 及 GlobalTP 這兩個 Logic<br/>
(2) 選擇使用 Logic 'CurrentItem'<br/>
(3) 透過 'alg_list' 設定要使用的 Alg，此 rec_logic 會依序使用 I2I_Model、I2I_Model、C2I_Model 及 CP2I_Model 這四個 Alg<br/>
(4) 選擇使用 Alg 'I2I_Model'<br/>
(5) Alg 有相關參數可做調整<br/>
(6) Logic 有相關參數可做調整<br/>
(7) Rec_logic 有相關參數可做調整<br/>


### Rec API 參考 Rec_logic 產生推薦項目的運作方式
Rec API 會依照 logic_list 內 Logic 的順序，從第一個 Logic 開始使用，若已經產生出足夠的 rec_items，便會停止參考後續的 Logic。<br/>


## 模型演算法 Alg

Alg 會從後端資料庫讀取 model 資料，根據模型演算法邏輯產生 rec_gids，參考的 model 可從參數 'ref_model' 做設定，Alg 也提供了其他相關參數可做設定。<br/>

### Alg 'I2I_Model'

#### 模型演算法說明
參考 Rec API 傳入之 gid 產生推薦項目，會用 gid 去後端資料庫查詢 key 包含有 gid 資訊 且 value 為 gid list 的 model 產生 rec_gids，一個 model 包含多筆 model rules，資料範例如下：<br/>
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

#### 模型演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'I2I_Model' | String | V
ref_model | 參考的 model name，例如 'cvpn_i2i' | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'C2I_Model'

#### 模型演算法說明
參考 Rec API 傳入之 categ_code 產生推薦項目，會用 categ_code 去後端資料庫查詢 key 包含有 category_code 資訊 且 value 為 gid list 的 model 產生 rec_gids，一個 model 包含多筆 model rules，資料範例如下：<br/>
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

#### 模型演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'C2I_Model' | String | V
ref_model | 參考的 model name，例如 'tp' | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'CP2I_Model'

#### 模型演算法說明
參考 Rec API 傳入之 categ_code 產生推薦項目，模型演算法會找到 categ_code 的上一層 parent_categ_code，再用 parent_categ_code 去後端資料庫查詢 key 包含有 parent_categ_code 資訊 且 value 為 gid list 的 model 產生 rec_gids，一個 model 包含多筆 model rules，資料範例如下：<br/>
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

#### 模型演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'CP2I_Model' | String | V
ref_model | 參考的 model name，例如 'tp' | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'U2I_Model'

#### 模型演算法說明
參考 Rec API 傳入之 uid 產生推薦項目，會用 uid 去後端資料庫查詢 key 包含有 uid 資訊 且 value 為 gid list 的 model 產生推薦項目，一個 model 包含多筆 model rules，資料範例如下：<br/>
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

#### 模型演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'U2I_Model' | String | V
ref_model | 參考的 model name，例如 'uuu_u2i' | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 


### Alg 'T2I_Model'

#### 模型演算法說明
參考 tag 產生推薦項目，會用 tag 去後端資料庫查詢 key 包含有 tag 資訊 且 value 為 gid list 的 model 產生推薦項目，一個 model 包含多筆 model rules，資料範例如下：<br/>
```
redis-node-01:6379> scan 0 match *t2i_test* count 100
1) "666"
2)  1) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_A=tag_value1\"]"
    2) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_A=tag_value2\"]"
    3) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_A=tag_value3\"]"
    4) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_B=tag_value4\"]"
    5) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_B=tag_value5\"]"
    6) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_B=tag_value6\"]"
    7) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_C=tag_value7\"]"
    8) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_C=tag_value8\"]"
    9) "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_C=tag_value9\"]"
redis-node-01:6379>
```

一條 model rule 的資料範例如下：
```
redis-node-01:6379> lrange "[\"com_mod_20200101\",\"t2i_test\",\"tag_field_A=tag_value3\"]" 0 -1
1) "{\"indicators_raw\": \"rec_gid31:94.9,rec_gid32:94.5,rec_gid33:94.4,rec_gid34:94.2\"}"
redis-node-01:6379>
```

#### 模型演算法參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'T2I_Model' | String | V
ref_model | 參考的 model name，例如 'ttt_t2i' | String | V
weight | 設定 model 推薦項目 score 的權重，通常用於 [Ensemble](#ensemble)<br/>預設值為 1 | double |
random_by_vig | 是否啟用 [VIG 隨機換位機制](#vig-隨機換位機制)<br/>預設值為 true | boolean | 



## 邏輯 Logic
Logic 可結合多個模型演算法依照特定推薦邏輯產生出 rec_items，可透過參數 'alg_list' 設定要使用的模型演算法，Logic 也提供了其他相關參數可做設定。<br/>

### Logic 'CurrentItem'

#### 邏輯說明
參考目前頁面的資訊產生推薦項目，可透過 Rec API 參數 gid、categ_code 或 uid 傳入，依照 alg_list 內 Alg 的順序，從第一個模型演算法開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的模型演算法。<br/>
<br/>
CurrentItem 產生推薦清單的方式以下圖做說明，假設 topk 設為 8，參考 Rec API 傳入之參數(e.g. gid or categ_code)，先使用 Alg1 參考 current_item_info1 (e.g. gid) 產生 8 個 rec_gids，若不足 8 個模型演算法推薦項目，再使用 Alg2 參考 current_item_info2 (e.g. categ_code) 產生 8 個模型演算法推薦項目，最後會被推薦出來的 rec_items 會有 7 個，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid21、rec_gid22、rec_gid23 及 rec_gid24。因 topk 設為 8，但 CurrentItem 實際只產生出 7 個 rec_items，剩下的 1 個 rec_items 將由後續的 Logic 產生。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example5.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'CurrentItem' | String | V
alg_list | 使用的 [模型演算法 Alg](#模型演算法-alg) 清單 | List<Object> | V | 
weight_of_alg_rec_gids_size | 調整模型演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 
add_rescore_tag_list_score | 是否要將 rescore tag score 加到原有 score，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
weight_of_rescore_tag_list_score | rescore tag score 權重<br/>預設值為 100  | double |  
use_all_alg_rec_gids | 是否參考所有模型演算法推薦項目，通常用於 [Ensemble](#ensemble)。<br/>預設值為 false | boolean | 
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 
random_by_shuffle | 打亂 CurrentItem 推薦項目的順序<br/>預設值為 false | boolean | 


### Logic 'ClickStream'

#### 邏輯說明
參考使用者的線上瀏覽歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個模型演算法開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的模型演算法。<br/>
<br/>
歷程取得的方式是根據 Rec API 參數傳入之 ven_guid 或 uid，透過 User Alignment 得到 user 的跨裝置瀏覽歷程，每個 uid 最多參考近 6 個 ven_guid，每個 ven_guid 最多參考近 61 個歷程，這些歷程會被存在「歷程池(cs_pool)」中，依時間由新到舊排列，最新的歷程會被放在第一個，優先被使用，ClickStream 會從歷程池中取得「參考歷程(ref_cs)」用來產生推薦清單。<br/>
<br/>
ClickStream 產生推薦清單的方式以下圖做說明，假設 topk 設為 8，參考歷程(ref_cs)的數量為 2，每個 Alg 會同時參考 2 個歷程，採平均分配的方式決定每個歷程參考的 rec_gids 數量，即 8 / 2 = 4 (無條件進位取 4)，每個歷程最多會採用 4 個 rec_gids，Alg1 因為只產生了 7 個 rec_gids，不足 8 個，再以同樣方式繼續使用 Alg2 產生 rec_gids，最後會被推薦出來的 rec_items 共有 8 個，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid21、rec_gid22、rec_gid23、rec_gid24 及 rec_gid31。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example6.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'ClickStream' | String | V
alg_list | 使用的 [模型演算法 Alg](#模型演算法-alg) 清單 | List<Object> | V | 
random_cs_pool_order | 是否隨機排序歷程池(cs_pool)中的歷程<br/>預設值為 false | boolean | 
num_of_ref_cs | 參考歷程(ref_cs)的數量<br/>預設值為 5 | int |
random_ref_cs_order | 是否隨機排序從歷程池取出來的參考歷程(ref_cs)<br/>預設值為 true | boolean | 
append_user_prefer_goods_to_ref_cs | 是否將 user_prefer_goods 放在參考歷程(ref_cs)的後面<br/>預設值為 false | boolean | 
num_of_ref_user_prefer_goods | 參考 user_prefer_goods 的數量<br/>預設值為 5 | int | 
append_cartadd_goods_to_ref_cs | 是否將 cartadd_goods 放在參考歷程(ref_cs)的後面<br/>預設值為 false | boolean | 
num_of_ref_cartadd_goods | 參考 cartadd_goods 的數量<br/>預設值為 5 | int | 
cs_must_in_current_categ_code | 參考歷程的 gid 是否必須隸屬於 Rec API 參數傳入之 category_code 下，通常用於分類頁推薦<br/>預設值為 false | boolean | 
insert_cs_item_to_rec_items_first | 是否將歷程本身(CS_ITEM)加入到推薦清單<br/>預設值為 true | boolean | 
weight_of_alg_rec_gids_size | 調整模型演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 
max_size_of_rec_item_per_op | 限制每個歷程參考每個模型演算法可推薦出的商品個數<br/>預設值為 Integer.MAX_VALUE | int | 
group_category_code_le | 參考第幾層的 category_code 進行 grouping，用來限制每個 group 的商品數<br/>預設值為 "" (表示不做 grouping) | String | 
max_size_of_rec_item_per_group | 限制每個 group 的商品數<br/>預設值為 Integer.MAX_VALUE | int | 
add_rescore_tag_list_score | 是否要將 rescore tag score 加到原有 score，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
weight_of_rescore_tag_list_score | rescore tag score 權重<br/>預設值為 100 | double |  
use_all_alg_rec_gids | 是否參考所有模型演算法推薦項目，通常用於 [Ensemble](#ensemble)。<br/>預設值為 false | boolean | 
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 


### Logic 'CurrentPosition'

#### 邏輯說明
參考目前頁面的資訊產生推薦項目，可透過 Rec API 參數 f_categ_info、w_categ_info 或 ref_info 傳入，並透過 ref_from 設定參考來源，依照 alg_list 內 Alg 的順序，從第一個模型演算法開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的模型演算法。<br/>
<br/>
CurrentPosition 產生推薦清單的方式以下圖做說明，假設 topk 設為 8，ref_info 的數量為 2，每個 Alg 會同時參考 2 個 ref_info 項目，採平均分配的方式決定每個 ref_info 項目參考的 rec_gids 數量，即 8 / 2 = 4 (無條件進位取 4)，每個 ref_info 項目最多會採用 4 個 rec_gids，Alg1 因為只產生了 7 個 rec_gids，不足 8 個，再以同樣方式繼續使用 Alg2 產生 rec_gids，最後會被推薦出來的 rec_items 共有 8 個，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid21、rec_gid22、rec_gid23、rec_gid24 及 rec_gid31。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example8.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'CurrentPosition' | String | V
alg_list | 使用的 [模型演算法 Alg](#模型演算法-alg) 清單 | List<Object> | V | 
ref_from | 參考來源，可設定為 f_categ_info、w_categ_info 或 ref_info<br/>預設值為 "ref_info" | String | 
num_of_ref_info_item | 參考 ref_info 項目的數量<br/>預設值為 Integer.MAX_VALUE | int | 
random_ref_info_item_order | 隨機或依排列順序選取 ref_info 項目<br/>預設值為 true | boolean | 
max_size_of_rec_item_per_alg | 限制每個模型演算法可推薦出的商品個數<br/>預設值為 Integer.MAX_VALUE | int | 
weight_of_topk | 調整模型演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 


### Logic 'GlobalTP'

#### 邏輯說明
參考全站熱門商品產生推薦項目。<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'GlobalTP' | String | V


### Logic 'TagList'

#### 邏輯說明
參考 Tag 的資訊產生推薦項目，可透過 Rec API 參數 ref_tag_list 傳入，依照 alg_list 內 Alg 的順序，從第一個模型演算法開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的模型演算法。<br/>
<br/>
TagList 產生推薦清單的方式以下圖做說明，假設 topk 設為 8，tag 的數量為 2，每個 Alg 會同時參考 2 個 tag 項目，採平均分配的方式決定每個 tag 項目參考的 rec_gids 數量，即 8 / 2 = 4 (無條件進位取 4)，每個 tag 項目最多會採用 4 個 rec_gids，Alg1 因為只產生了 7 個 rec_gids，不足 8 個，再以同樣方式繼續使用 Alg2 產生 rec_gids，最後會被推薦出來的 rec_items 共有 8 個，依序為 rec_gid11、rec_gid12、rec_gid13、rec_gid21、rec_gid22、rec_gid23、rec_gid24 及 rec_gid31。<br/>

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example11.JPG)<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'TagList' | String | V
alg_list | 使用的 [模型演算法 Alg](#模型演算法-alg) 清單 | List<Object> | V | 
num_of_ref_tag | 參考 ref_info 項目的數量<br/>預設值為 Integer.MAX_VALUE | int | 
random_ref_tag_order | 隨機或依排列順序選取 ref_info 項目<br/>預設值為 true | boolean | 
max_size_of_rec_item_per_alg | 限制每個模型演算法可推薦出的商品個數<br/>預設值為 Integer.MAX_VALUE | int | 
weight_of_topk | 調整模型演算法推薦項目數量的權重，參考[推薦項目數量權重調整機制](#推薦項目數量權重調整機制)<br/>預設值為 1 | double | 
append_current_item_tag_list_to_ref_tag_list | 是否將當下 item 的 tag 加到 ref_tag list<br/>預設值為 false | boolean | 
i2t_ref_model | 啟用 append_current_item_tag_list_to_ref_tag_list 時，參考的 i2t_ref_model<br/>預設值為 "i2t" | String | 
append_current_user_tag_list_to_ref_tag_list | 是否將當下 user 的 tag 加到 ref_tag list<br/>預設值為 false | boolean | 
u2t_ref_model | 啟用 append_current_user_tag_list_to_ref_tag_list 時，參考的 u2t_ref_model<br/>預設值為 "u2t" | String | 
add_rescore_tag_list_score | 是否要將 rescore tag score 加到原有 score，通常用於 [Tag Re-Order](#tag-re-order)<br/>預設值為 false | boolean | 
weight_of_rescore_tag_list_score | rescore tag score 權重<br/>預設值為 100 | double |  
use_all_alg_rec_gids | 是否參考所有模型演算法推薦項目，通常用於 [Ensemble](#ensemble)。<br/>預設值為 false | boolean | 
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 


### Logic 'Group_FavorCateg'

#### 邏輯說明
參考使用者的線上歷程產生樓層推薦，樓層推薦包含樓層的排序及各樓層的推薦商品。<br/>
<br/>
樓層的排序會參考使用者在歷程池中的所有歷程進行彙整，彙整出 user 的偏好類別及偏好樓層，依 user 的樓層偏好程度將樓層由上到下排列。每個樓層內的推薦商品會參考 user 的偏好類別產生推薦。<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'Group_FavorCateg' | String | V
group_category_le | 統計偏好類別的 le<br/>預設值為 "3" | String |


### Logic 'FavoriteCategory'

#### 邏輯說明
參考使用者的線上瀏覽歷程推薦偏好類別(favorite category)。<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'FavoriteCategory' | String | V
category_le | 統計第幾層的偏好類別<br/>預設值為 "4" | String |


### Logic 'GetItems_ESL2BoolQS'

#### 邏輯說明
搜尋 Elasticsearch 中帶有標籤(Tags)的商品，產生標籤搜尋推薦項目，搜尋的語法可透過 Rec API 參數 query_string 傳入。<br/>

#### 邏輯參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'GetItems_ESL2BoolQS' | String | V
append_user_tags_to_query_string | 是否將 user tags 加入至 query_string 做搜尋<br/>預設值為 true | String |
u2t_ref_model | 啟用 append_user_tags_to_query_string 時，參考的 u2t_ref_model<br/>預設值為 "u2t" | String |
min_score | 搜尋結果的分數至少要多少分才能成為標籤搜尋推薦項目<br/>預設值為 1.0 | Double |


### 進階用法

#### Ensemble
Ensemble 是指同時使用多個模型演算法，結合多個模型演算法推薦項目的分數，將推薦項目依照結合過後的分數由高到低排序，分數最高的推薦項目會在第一個。使用 Ensemble 能產生出更精準的推薦清單。<br/>
示範的 rec_logic 如下：
```
{
   "rec_logic":{
      "logic_list":[
         {
            "logic_name":"CurrentItem", ------------------------- (1)
            "alg_list":[
               {
                  "alg_name":"I2I_Model", ----------------------- (2)
                  "ref_model":"cvpn_i2i", ----------------------- (3)
                  "weight":1 ------------------------------------ (4)
               },
               {
                  "alg_name":"C2I_Model", ----------------------- (5)
                  "ref_model":"tp", ----------------------------- (6)
                  "weight":1
               }
            ],
            "weight_of_alg_rec_gids_size":15, ------------------- (7)
            "use_all_alg_rec_gids":true, ------------------------ (8)
            "sort_by_score":true -------------------------------- (9)
         },
         {
            "logic_name":"GlobalTP"
         }
      ]
   }
}
```
(1) 選擇使用 Logic 'CurrentItem' 做 Ensemble<br/>
(2) 選擇使用 Alg 'I2I_Model' 加入做 Ensemble<br/>
(3) I2I_Model 參考 'cvpn_i2i' model<br/>
(4) weight 可調整 Alg 的分數權重，score = score * weight<br/>
(5) 選擇使用 Alg 'C2I_Model' 加入做 Ensemble<br/>
(6) C2I_Model 參考 'tp' model<br/>
(7) 調整 weight_of_alg_rec_gids_size，加大參考模型演算法推薦項目數量的權重，在 ensemble 通常會設成 topk<br/>
(8) use_all_alg_rec_gids 設定為 true，讓所有模型演算法項目都可以拿進來做 ensemble，不會因為邏輯推薦項目(rec_items)數量已滿足 topk 而停止參考後續的模型演算法推薦項目<br/>
(9) sort_by_score 設定為 true，讓推薦項目根據做過 ensemble 的 score 排序<br/>


#### Tag Re-Order
Tag Re-Order 是指參考「商品被標記的 tag (item-tag)」及「使用者身上的 tag (user-tag)」，重新調整推薦項目的分數，將推薦項目依照調整過後的分數由高到低排序，分數最高的推薦項目會在第一個。使用 Tag Re-Order 能產生出更個人化的推薦清單。<br/>
<br/>
<br/>
![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/user_item_tag_example.JPG)
<br/>
<br/>
示範的 rec_logic 如下：
```
{
   "rec_logic":{
      "add_current_user_tag_list_to_rescore_tag_list": true, --- (1)
      "show_all_rescore_tag_list": true, ----------------------- (2)
      "logic_list":[
         {
            "logic_name":"CurrentItem",
            "alg_list":[
               {
                  "alg_name":"I2I_Model",
                  "ref_model":"cvpn_i2i",
                  "weight":1
               },
               {
                  "alg_name":"C2I_Model",
                  "ref_model":"tp",
                  "weight":1
               }
            ],
            "weight_of_alg_rec_gids_size":15,
            "use_all_alg_rec_gids":true,
            "add_rescore_tag_list_score":true, ------------------ (3)
            "weight_of_rescore_tag_list_score":100, ------------- (4)
            "sort_by_score":true -------------------------------- (5)
         },
         {
            "logic_name":"GlobalTP"
         }
      ],
      "detect_goods_name_key_tag_list_by_click_stream":false ---- (6)
   }
}
```
(1) add_current_user_tag_list_to_rescore_tag_list 設定為 true，將 user 身上帶的 tag 加入 rescore_tag_list<br/>
(2) show_all_rescore_tag_list 設定為 true，將呈現所有 show_all_rescore_tag_list；若設定為 false，只為呈現有 match 的 tag<br/>
(3) add_rescore_tag_list_score 設定為 true，將 rescore_tag 的分數加到推薦項目的分數上<br/>
(4) weight_of_rescore_tag_list_score 用來設定 tag 分數的權重，tag score = tag score * rescore_tag_list_score_weight<br/>
(5) sort_by_score 設定為 true，讓推薦項目根據加上 rescore_tag score 的分數排序<br/>
(6) 若 detect_goods_name_rescore_tag_list_by_click_stream 設定為 true，可從瀏覽歷程偵測 user 的歷程 rescore_tag 並加到 rescore_tag list<br/>

## 補充說明

### 推薦項目數量權重調整機制
有些原因會造成 model 的推薦項目無法被使用，例如 availability 被設定為 0 或是推薦項目不存在於 goods 資料表，可以用參數 'weight_of_topk' 或 'weight_of_alg_rec_gids_size' 加大參考推薦項目數量，避免造成用來參考的 rec_gids 不足。<br/>
<br/>
以下圖做說明，假設 topk 設為 6，weight_of_topk (或 weight_of_alg_rec_gids_size) 設為 1.2，且 rec_gid13 及 rec_gid21 無法被使用，weighted_topk = topk * weight_of_topk = 6 * 1.2 = 7.2 (無條件進位取 8)，weighted_topk = 8 / 2 = 4 (無條件進位取 4)，每個 model 最多會參考 4 個 rec_gids，最後會被推薦出來的 rec_items 會有 6 個，依序為 rec_gid11、rec_gid12、rec_gid14、rec_gid22、rec_gid23 及 rec_gid24。若 weight_of_topk (或 weight_of_alg_rec_gids_size) 不做調整維持為 1，最後會被推薦出來的 rec_items 只會有 4 個，依序為 rec_gid11、rec_gid12、rec_gid22 及 rec_gid23。

![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/redis_ref_model_example10.JPG)


### VIG 隨機換位機制
VIG 是指 Very Important Good，VIG 隨機換位機制會隨機調整 model 推薦項目的順序，若商品是 VIG，會有 80% 機率被重新排列到 model 的前面，而非 VIG 只有 20% 的機率。<br/>
