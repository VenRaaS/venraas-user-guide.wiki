### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json form](#examples---post-with-json-form)
  * [GET with URI parameters](#examples----get-with-uri-parameters)  
  * [Parameters definition](#parameters-definition)
* [Response format](#response-format)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtOHc0STJjR3g1Zk0)

### Request format
We recommend apply Json with POST method for production recommendation requests and URI with GET method for testing. Not all recommendation options are available under URI request due to non-struct data presentation ability. 

#### Examples - POST with Json form

##### page_type="p"
```
POST
https://apir.venraas.tw/cupid/api/goods/rank

{
    "page_type":"p",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"pc",
    "token":"${token_value}",
    "b_categ_info":[ { "code":"314114" }, { "code":"312416" } ],
    "topk":10,
    "uid":"u01"
}
```

##### page_type="cap"
```
POST
http://apir.venraas.tw/cupid/api/goods/rank

{
    "page_type":"cap",
    "categ_code":"32902",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01",
    "w_categ_info":[ { "code":"158" } ]
}
```

#### Examples -  GET with URI parameters

##### page_type="p"
```
GET
https://apir.venraas.tw/cupid/api/goods/rank?page_type=p&ven_guid=c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822&device=pc&token=${token_value}&topk=10&uid=w%2BTHTJbJd1uDNYJttgytCw==
```

##### page_type="cap"
```
GET
http://apir.venraas.tw/cupid/api/goods/rank?page_type=cap&categ_code=32902&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10&uid=
```
url encode: + => %2B

#### Parameters definition
Name| Description | Json type | Default | Required
--- | --- | --- | --- | ---
token | the company id| string | | v
page_type | [page type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-page-type)  | string | | v
rec_pos | recommendation position | string | |
ven_guid | global unique id | string | |  v
ven_session | session id	| string | | 
uid | customer id | string | |
gid | goods id (goods code) | string | | 
categ_code | category code | string | | 
rec_type | recommendation type | string | |
rec_code | recommendation code | string | |
w_categ_info | white category code, the recommendation items must belong to the $w_categ_code | object array | | the code should belongs with the direct ancestor of the $categ_code
b_categ_info | black category code, the recommendation items can't be derived from the $b_categ_code | object array | | 
topk | number of response objects | number | 15 | 
geo_lat | Latitude of the device | number | |
geo_lon | Longitude of the device | number | |
device | [device type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-device-type)  | string | | 
chk_items | checkout item | string array | | 

### Response format
#### Example
```
{  
    "recomd_id":"181_A78965894C6C7759_144009004237941845",
    "recomd_list":[  
        {  
            "id":3364738,
            "name":"【Apacer宇瞻】32GB AH223白色達人隨身碟-速達",
            "score":0.0,
            "sale_price" : 299
            "categ_code":null,
            "method":null,
            "why":null,
            "group_id":null
        },
        {  
            "id":2427235,
            "name":"【wenstom】microUSB/USB雙頭 32G 手機隨身碟/雙頭碟",
            "score":0.0,
            "sale_price" : 1580
            "categ_code":null,
            "method":null,
            "why":null,
            "group_id":null
        }
    ]
}
```

#### Fields definition
Name (outer) | Name (nested) | Description 
--- | --- | --- 
recomd_id | | recommendation log id  
recomd_list | |an array which contains recommendation items
 | id | item (goods) id
 | name | item (goods) name
 | score | item (goods) ranking score
 | sale_price | item (goods) price
 | categ_code | the category code which item belongs to
 | goods_page_url| the goods **page** url 
 | goods_img_url | the goods **image** url 
 | method | the methodology of the recommendation 
 | why | recommendation reason
 | group_id | recommendation group

### rec_code and rec_logic mapping

rec_code: ClickStream
```
rec_logic:
{
"logic_list":[
{
"logic_name":"TAKE_N_FROM_CS",
"logic_params":{
"rec_algs":[
"COOC_SINGLE_WITH_CS_ITEM",
"TP",
"TP_PARENT"
],
"num_of_ref_ops":5,
"is_random_ops_order":true,
"is_filter_out_last_7_day_bought_items":true,
"is_cs_must_in_current_categ_code":false
}
},
{
"logic_name":"TAKE_N_FROM_WCATEG",
"logic_params":{
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"COOC_SINGLE",
"TP",
"TP_PARENT"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL_FIN"
]
}
}
],
"is_sort_by_socre":false
}
```
rec_code: ClickStream_COOC_MULTI
```
rec_logic:
{
"logic_list":[
{
"logic_name":"TAKE_N_FROM_CS",
"logic_params":{
"rec_algs":[
"COOC_MULTI",
"TP",
"TP_PARENT"
],
"num_of_ref_ops":5,
"is_random_ops_order":true,
"is_filter_out_last_7_day_bought_items":true,
"is_cs_must_in_current_categ_code":false
}
},
{
"logic_name":"TAKE_N_FROM_WCATEG",
"logic_params":{
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"COOC_SINGLE",
"TP",
"TP_PARENT"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL_FIN"
]
}
}
],
"is_sort_by_socre":false
}
```
rec_code: ClickStreamInCategCode
```
rec_logic:
{
"logic_list":[
{
"logic_name":"TAKE_N_FROM_CS",
"logic_params":{
"rec_algs":[
"COOC_SINGLE_WITH_CS_ITEM",
"TP",
"TP_PARENT"
],
"num_of_ref_ops":5,
"is_random_ops_order":true,
"is_filter_out_last_7_day_bought_items":true,
"is_cs_must_in_current_categ_code":true
}
},
{
"logic_name":"TAKE_N_FROM_WCATEG",
"logic_params":{
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"COOC_SINGLE",
"TP",
"TP_PARENT"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL_FIN"
]
}
}
],
"is_sort_by_socre":false
}
```
rec_code: FavorCateg
```
rec_logic:
{
"logic_list":[
{
"logic_name":"GROUP_FAVOR_CATEG",
"logic_params":{
"is_random_ops_order":true,
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"TAKE_N_FROM_WCATEG",
"logic_params":{
"is_filter_out_last_7_day_bought_items":true
}
}
],
"is_sort_by_socre":false
}
```
rec_code: AlsoView
```
rec_logic:
{
"logic_list":[
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"COOC_SINGLE",
"TP",
"TP_PARENT"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"TAKE_N_FROM_WCATEG",
"logic_params":{
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"TAKE_N_FROM_CS",
"logic_params":{
"rec_algs":[
"COOC_SINGLE_WITH_CS_ITEM",
"TP",
"TP_PARENT"
],
"num_of_ref_ops":5,
"is_random_ops_order":true,
"is_filter_out_last_7_day_bought_items":true,
"is_cs_must_in_current_categ_code":false
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL"
],
"is_filter_out_last_7_day_bought_items":true
}
},
{
"logic_name":"CURRENT",
"logic_params":{
"rec_algs":[
"TP_GLOBAL_FIN"
]
}
}
],
"is_sort_by_socre":false
}
```