## TOC
* [Overview](#overview)
  * [使用 Rec_logic 與 Rec API 溝通，設計推薦清單](#使用-rec_logic-與-rec-api-溝通設計推薦清單)
  * [Rec_logic 的成員 - Alg 及 Logic](#rec_logic-的成員---alg-及-logic)
  * [一個 Rec_logic 範例](#一個-rec_logic-範例)
  * [Rec API 參考 Rec_logic 產生推薦項目的運作方式](#rec-api-參考-rec_logic-產生推薦項目的運作方式)
  * [進階用法](#進階用法)
    * [Ensemble](#ensemble)
    * [Tag Re-Order](#tag-re-order)
   

* [Logic](#logic)
  * [ClickStream](#logic-clickstream)
  * [CurrentItem](#overview)
  * [CurrentPosition](#overview)
  * [FavoriteCategory](#overview)
  * [GlobalTP](#overview)
  * [Group_FavorCateg](#overview)
  * [WhiteCategory](#overview)  => replace by CurrentPosition
  * [FavorCategory](#overview)  => replace by CurrentPosition

* [Alg](#alg)
  * [I2I_Model](#alg-i2i_model)
  * [C2I_Model](#overview)
  * [CP2I_Model](#overview)
  * [U2I_Model](#overview)

## Overview

### 使用 Rec_logic 與 Rec API 溝通，設計推薦清單
Rec_logic 是一個採用 JSON 格式的語法，用來與 Rec API 溝通，可透過修改 Rec_logic 來設計推薦清單的內容。

### Rec_logic 的成員 - Alg 及 Logic
Alg 是推薦演算法，連接到 MS 資料庫的 model 資料，提供了相關參數可做設定；Logic 是推薦邏輯，可結合多種 Alg 依照特定邏輯產生出推薦項目，也提供了相關參數可做設定。Rec_logic 內可使用多個 Logic，透過參數 'logic_list' 設定；每個 Logic 內可使用多個 Alg，透過參數 'alg_list' 設定。Rec_logic 本身也提供了相關參數可做設定。<br/>
<br/>
![](https://raw.githubusercontent.com/VenRaaS/venraas-user-guide/master/img/rec_logic_architecture.JPG)


### 一個 Rec_logic 範例
```
{
   "rec_logic":{
      "logic_list":[
         {
            "logic_name":"CurrentItem",
            "alg_list":[
               {
                  "ref_model":"cooc_pn",
                  "weight":1,
                  "alg_name":"I2I_Model",
                  "is_random_by_vig":false
               },
               {
                  "ref_model":"content_i2i",
                  "weight":1,
                  "alg_name":"I2I_Model",
                  "is_random_by_vig":false
               },
               {
                  "ref_model":"tp",
                  "weight":1,
                  "alg_name":"C2I_Model",
                  "is_random_by_vig":false
               },
               {
                  "ref_model":"tp",
                  "weight":1,
                  "alg_name":"CP2I_Model",
                  "is_random_by_vig":false
               }
            ],
            "weight_of_alg_rec_gids_size":1.5,
            "sort_by_socre":false
         },
         {
            "logic_name":"ClickStream",
            "num_of_ref_cs":5,
            "alg_list":[
               {
                  "ref_model":"cooc_i2i",
                  "weight":1,
                  "alg_name":"I2I_Model",
                  "is_random_by_vig":false
               }
            ],
            "weight_of_alg_rec_gids_size":1.5,
            "sort_by_socre":false,
            "insert_cs_item_to_rec_items_first":true,
            "cs_must_in_current_categ_code":false,
            "use_all_alg_rec_gids":false,
            "random_cs_order":true
         },
         {
            "logic_name":"WhiteCategory",
            "weight_of_alg_rec_gids_size":1.5
         },
         {
            "logic_name":"GlobalTP"
         }
      ],
      "filter_out_last_7_day_bought_items":true,
      "filter_out_last_60_unfav_items":true
   }
}
```

### Rec API 參考 Rec_logic 產生推薦項目的運作方式
依照 logic_list 內 Logic 的順序，從第一個 Logic 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Logic。<br/>
...


### 進階用法

#### Ensemble
結合多個 model 的分數，將分數較高的推薦項目往前排，示範的 rec_logic 如下：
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



## Logic

### Logic 'ClickStream'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'ClickStream' | String | V
alg_list | [Alg](https://github.com/VenRaaS/rec-api/wiki/Rec_logic#alg) array | List<Object> | V | 
num_of_ref_cs | 參考歷程數<br/>預設值為 5 | int |
random_cs_pool_order | 是否啟用歷程池機制，歷程池目前預設為近60步歷程<br/>預設值為 false | boolean | 
random_ref_cs_order | 隨機或依時間近遠選取歷程，true為隨機<br/>預設值為 true | boolean | 
append_user_prefer_goods_to_ref_cs | <br/>預設值為 false | boolean | 
num_of_ref_user_prefer_goods | <br/>預設值為 5 | int | 
append_cartadd_goods_to_ref_cs | <br/>預設值為 false | boolean | 
num_of_ref_cartadd_goods | <br/>預設值為 5 | int | 
cs_must_in_current_categ_code | 參考的歷程是否必須隸屬於傳入之 category_code 下 (通常用於分類頁推薦)<br/>預設值為 false | boolean | 
insert_cs_item_to_rec_items_first | 推薦清單中是否包含歷程本身<br/>預設值為 true | boolean | 
max_size_of_rec_item_per_op | 限制每個歷程參考每個model可推薦出的商品個數 (Y2)，因此每個歷程推薦的商品個數為 min(Y1, Y2)。(目前沒有設)<br/>預設值為 Integer.MAX_VALUE | int | 
use_all_alg_rec_gids | 是否參考 model 的所有推薦項目 (false為當「目標推薦個數足夠」即停止，目標推薦個數 = weight_of_alg_rec_gids_size * topk)<br/>預設值為 false | boolean | 
weight_of_alg_rec_gids_size | 每個歷程推薦出的商品個數 (Y1) = (此值 * topk) /取得歷程個數<br/>預設值為 1 | double | 
group_category_code_le | 參考第3層的category_code進行grouping<br/>預設值為 "" | String | 
max_size_of_rec_item_per_group | 限制每個group的商品數<br/>預設值為 Integer.MAX_VALUE | int | 
add_key_tag_list_score | <br/>預設值為 false | boolean | 
key_tag_list_score_weight | <br/>預設值為 100  | double |  
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 


### Logic 'CurrentItem'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。...........................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'CurrentItem' | String | V
alg_list | [Alg](https://github.com/VenRaaS/rec-api/wiki/Rec_logic#alg) array | List<Object> | V | 
use_all_alg_rec_gids | 是否參考 model 的所有推薦項目 (false為當「目標推薦個數足夠」即停止，目標推薦個數 = weight_of_alg_rec_gids_size * topk)<br/>預設值為 false | boolean | 
weight_of_alg_rec_gids_size | 每個歷程推薦出的商品個數 (Y1) = (此值 * topk) /取得歷程個數<br/>預設值為 1 | double | 
add_key_tag_list_score | <br/>預設值為 false | boolean | 
key_tag_list_score_weight | <br/>預設值為 100  | double |  
sort_by_score | 根據 score 對推薦清單進行排序<br/>預設值為 false | boolean | 


### Logic 'CurrentPosition'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。...........................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'CurrentPosition' | String | V
alg_list | [Alg](https://github.com/VenRaaS/rec-api/wiki/Rec_logic#alg) array | List<Object> | V | 
ref_from | 參考來源<br/>預設值為 "ref_info" | String | 
num_of_ref_info_item | 參考 ref_info item 數量<br/>預設值為 Integer.MAX_VALUE | int | 
random_ref_info_item_order | 隨機或依次序取 ref_info item，true 為隨機<br/>預設值為 true | boolean | 
max_size_of_rec_item_per_alg | 限制每個歷程參考每個 alg 可推薦出的商品個數 (Y2)，因此每個歷程推薦的商品個數為 min(Y1, Y2)。(目前沒有設)<br/>預設值為 Integer.MAX_VALUE | int | 
weight_of_topk | 每個歷程推薦出的商品個數 (Y1) = (此值 * topk) /取得歷程個數...............<br/>預設值為 1 | double | 


### Logic 'FavorCategory'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。..........................................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'FavorCategory' | String | V
alg_list | [Alg](https://github.com/VenRaaS/rec-api/wiki/Rec_logic#alg) array | List<Object> | V | 
num_of_ref_fc | 參考偏好類別數量<br/>預設值為 Integer.MAX_VALUE | int |
random_fc_order | 隨機或依???????時間近遠選取歷程，true 為隨機<br/>預設值為 true | boolean | 
weight_of_alg_rec_gids_size | 每個 alg?? 推薦出的商品個數 (Y1) = (此值 * topk) /取得歷程個數<br/>預設值為 1 | double | 
max_size_of_rec_item_per_fc | 限制每個fc???參考每個model可推薦出的商品個數 (Y2)，因此每個歷程推薦的商品個數為 min(Y1, Y2)。(目前沒有設)<br/>預設值為 Integer.MAX_VALUE | int | 


### Logic 'FavoriteCategory'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。..........................................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'FavoriteCategory' | String | V
alg_list | [Alg](https://github.com/VenRaaS/rec-api/wiki/Rec_logic#alg) array | List<Object> | V | 
category_le | 統計偏好類別的 le<br/>預設值為 "4" | String |


### Logic 'GlobalTP'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。..........................................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'GlobalTP' | String | V


### Logic 'Group_FavorCateg'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。..........................................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'Group_FavorCateg' | String | V
group_category_le | 統計樓層偏好類別的 le<br/>預設值為 "3" | String |


### Logic 'WhiteCategory'

#### 邏輯說明
參考使用者的線上歷程產生推薦項目，依照 alg_list 內 Alg 的順序，從第一個 Alg 開始使用，若已經產生出足夠的推薦項目，便會停止參考後續的 Alg。..........................................<br/>

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
logic_name | 必須設定為 'WhiteCategory' | String | V
weight_of_alg_rec_gids_size | 每個 alg?? 推薦出的商品個數 (Y1) = (此值 * topk) /取得歷程個數<br/>預設值為 1 | double | 



## Alg

### Alg 'I2I_Model'

#### 演算法說明
參考 key 為 gid 且 value 為 gid list 的 model 產生推薦項目，model 資料範例如下：<br/>
gid1 -> gid2, gid3, gid4<br/>
gid5 -> gid6, gid7, gid8<br/>
...

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'I2I_Model' | String | V
ref_model | 參考的 model (MS model name) e.g. 'cooc_i2i' / 'content_i2i' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重 (用於 emsemble 調整)<br/>預設值為 1 | double |
random_by_vig | 是否採用 VIG 隨機換位機制<br/>預設值為 true | boolean | 


### Alg 'C2I_Model'

#### 演算法說明
參考 key 為 category_code 且 value 為 gid list 的 model 產生推薦項目，model 資料範例如下：<br/>
categ_code1 -> gid2, gid3, gid4<br/>
categ_code5 -> gid6, gid7, gid8<br/>
...

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'CP2I_Model' | String | V
ref_model | 參考的 model (MS model name) e.g. 'tp' / 'tpm' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重 (用於 emsemble 調整)<br/>預設值為 1 | double |
random_by_vig | 是否採用 VIG 隨機換位機制<br/>預設值為 true | boolean | 


### Alg 'CP2I_Model'

#### 演算法說明
參考 key 為 category_code 且 value 為 gid list 的 model 產生推薦項目，model 資料範例如下：<br/>
categ_code1 -> gid2, gid3, gid4<br/>
categ_code5 -> gid6, gid7, gid8<br/>
...

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'CP2I_Model' | String | V
ref_model | 參考的 model (MS model name) e.g. 'tp' / 'tpm' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重 (用於 emsemble 調整)<br/>預設值為 1 | double |
random_by_vig | 是否採用 VIG 隨機換位機制<br/>預設值為 true | boolean | 


### Alg 'U2I_Model'

#### 演算法說明
參考 key 為 uid 且 value 為 gid list 的 model 產生推薦項目，model 資料範例如下：<br/>
uid1 -> gid2, gid3, gid4<br/>
uid5 -> gid6, gid7, gid8<br/>
...

#### 參數
參數名稱 | 說明 | 型態 | 必填 
--- | --- | --- | --- 
alg_name | 必須設定為 'U2I_Model' | String | V
ref_model | 參考的 model (MS model name) e.g. 'uuu_i2i' / 'uuu_i2i' / etc. | String | V
weight | 設定 model 推薦項目 score 的權重 (用於 emsemble 調整)<br/>預設值為 1 | double |
random_by_vig | 是否採用 VIG 隨機換位機制<br/>預設值為 true | boolean | 



### Properties of Model 'I2T_Model'
Field | Type | Description / Default Value
--- | --- | --- 
alg_name | String | 'I2T_Model'
ref_model | String | model ES type name ( 'i2t_cooc' etc. )
weight | double | 1
is_random_by_vig | boolean | true

### Properties of Model 'U2T_Model'
Field | Type | Description / Default Value
--- | --- | --- 
alg_name | String | 'U2T_Model'
ref_model | String | model ES type name ( 'u2t_ag' etc. )
weight | double | 1
is_random_by_vig | boolean | true