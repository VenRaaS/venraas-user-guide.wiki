### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json form](#examples---post-with-json-form)
    * [Basic](#basic)
      * [Portal page](#portal-page---rec_typeclickstream-rec_posp)
      * [Category page](#category-page---rec_typeclickstream-rec_poscap)
      * [Goods page](#goods-page---rec_typealsoview-rec_posgop)
      * [Cover Recommendation](#cover-recommendation---rec_typecoverrec-rec_poscover_rec)
    * [Advance](#advanced)
      * [Category page (Leaf)](#category-page-leaf---rec_typeclickstream-rec_poscap_leaf)
      * [Goods page (Click Stream)](#goods-page-click-stream---rec_typeclickstream-rec_posgop_cs)
      * [Search page](#search-page---rec_typeclickstream-rec_possep)
      * [Order page](#order-page---rec_typeclickstream-rec_posorp)
  * [GET with URI parameters](#examples----get-with-uri-parameters)  
  * [Parameters definition](#parameters-definition)
* [Response format](#response-format)
* [DHermes](#dhermes)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtOHc0STJjR3g1Zk0)

### Request format
We recommend POST with Json form (parameters) for production recommendation requests and URI with GET method for testing. Not all recommendation options are available under URI request due to unstructured data presentation ability. For example, b_categ_info & w_categ_info are unavailable.

#### Examples - POST with Json form
* `Content-Type: application/json` should be described in [http header](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields).

* jQuery invoking sample
  ```
  $.ajax({type:"POST", contentType: "application/json", dataType: "json", url:"https://apih.venraas.tw/hermes/api/goods/rank", data:'{"token":"xVtZLw5p4n","rec_pos":"p","rec_type":"ClickStream","uid":"venraaspt.gtm","device":"pc","topk":10,"ven_guid":"ven_guid","ven_session":"ven_session"}', success:function (data) { console.log(data); }});
  ```

##### Basic

###### Portal page - rec_type="ClickStream", rec_pos="p"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"p",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}"
}
```

###### Category page - rec_type="ClickStream", rec_pos="cap"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"cap",
    "rec_type": "ClickStream",
    "categ_code":"321232",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}",
    "w_categ_info":[ { "code":"321232" } ]
}
```


###### Goods page - rec_type="AlsoView", rec_pos="gop"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"gop",
    "rec_type":"AlsoView",
    "gid":"6188724",
    "categ_code":"368156",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}"
}
```


###### Cover Recommendation - rec_type="CoverRec", rec_pos="cover_rec"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"cover_rec",
    "rec_type":"CoverRec",
    "token":"${token_value}",
    "topk":60
}
```


##### Advanced

###### Portal page - rec_type="ClickStream", rec_pos="p_more"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"p_more",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":60,
    "uid":"${user_id}"
}
```

###### Category page (Leaf) - rec_type="ClickStream", rec_pos="cap_leaf"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"cap_leaf",
    "rec_type": "ClickStream",
    "categ_code":"368156",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}",
    "w_categ_info":[ { "code":"368156" } ]
}
```

###### Goods page (Click Stream) - rec_type="ClickStream", rec_pos="gop_cs"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"gop_cs",
    "rec_type":"ClickStream",
    "gid":"6188724",
    "categ_code":"368156",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}",
    "b_categ_info":[ { "code":"368156" } ]
}
```

###### Search page - rec_type="ClickStream", rec_pos="sep"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"sep",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}"
}
```

######  Order page - rec_type="ClickStream", rec_pos="orp"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"orp",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}"
}
```

###### Cart page - rec_type="AlsoLike", rec_pos="cart"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"cart",
    "rec_type":"AlsoLike",
    "ref_info":[{"gid":"123"},{"gid":"456"}],
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"${device_type}",
    "token":"${token_value}",
    "topk":10,
    "uid":"${user_id}"
}
```


#### Examples -  GET with URI parameters

###### Portal page - rec_type="ClickStream", rec_pos="p"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=p&rec_type=ClickStream&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822&device=pc&token=${token_value}&topk=10&uid=w%2BTHTJbJd1uDNYJttgytCw==
```

url should be encoded, for example, '+' => '%2B'

#### Parameters definition
Name| Description | Json type | Default | Required
--- | --- | --- | --- | ---
token | the company id| string | | v
page_type | [page type](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-page-type)  | string | | 
rec_pos | recommendation position | string | | v
ven_guid | global unique id | string | |  v
ven_session | session id	| string | | 
uid | customer id | string | | v if user login
gid | goods id (goods code) | string | | v if rec_pos=gop
categ_code | category code | string | | v if rec_pos=cap/gop
rec_type | recommendation type | string | | v
rec_code | recommendation code | string | |
w_categ_info | white category code, the recommendation items must belong to the $w_categ_code | object array | | the code should belongs with the direct ancestor of the $categ_code
b_categ_info | black category code, the recommendation items can't be derived from the $b_categ_code, e.g."b_categ_info":[{"code":"categ_code01"},{"code":"categ_code02"}] | object array | | 
blocklist | block item list, e.g."blocklist":[{"id":"gid01"},{"categ_code":"categ_code01"}] | object array | | 
ref_tag_list | reference tag list | object array | | 
rescore_tag_list | tag list for rescoring | object array | | 
topk | number of response objects | number | 15 | v
geo_lat | Latitude of the device | number | |
geo_lon | Longitude of the device | number | |
device | [device type](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-device-type)  | string | | v
chk_items | checkout item | string array | | 
insert_dt | insert_dt for off-line testing, ex.2016-04-01T14:47:11.883 | string array | | 

### Response format
#### Example
```
{
   "recomd_id":"rec-api-df_normal_119822_2511",
   "took": 7,
   "timed_out": false,
   "recomd_list":[
      {
         "id":"6325845",
         "name":"【宜蘭諾貝爾】人氣奶凍卷",
         "score":93.9,
         "sale_price":500.0,
         "category_code":"656325",
         "goods_page_url":"https://www.sampleec.com.tw/6325845.html?from_rec=rgc-01-vmvw_normal_1597325722_4899",
         "goods_img_url":"https://www.sampleec.com.tw/6325845.jpg",
         "ref_item_list":[
            {
               "item_name":"5524152",
               "alg_name":"I2I_Model",
               "ref_model":"cooc_pn",
               "score":93.9
            }
         ],
         "why":"",
         "sales":null,
         "msg_type":"bsim",
         "msg":"看此商品也看",
         "msg_score":93.9
      },
      {
         "id":"9653256",
         "name":"【蛋糕專賣】芋頭蛋糕捲",
         "score":92.8,
         "sale_price":360.0,
         "category_code":"126526",
         "goods_page_url":"https://www.sampleec.com.tw/9653256.html?from_rec=rgc-01-vmvw_normal_1597325722_4899",
         "goods_img_url":"https://www.sampleec.com.tw/9653256.jpg",
         "ref_item_list":[
            {
               "item_name":"5524152",
               "alg_name":"I2I_Model",
               "ref_model":"cooc_pn",
               "score":92.8
            }
         ],
         "why":"",
         "sales":"0",
         "msg_type":"bsim",
         "msg":"看此商品也看",
         "msg_score":92.8
      }
   ]
}
```

#### Fields definition
Name | Description
--- | --- 
recomd_id | recommendation id
took| how many milliseconds the major recommendation process took to execute
timed_out| whether the major recommendation process timed out (default timeout is 1000ms)
recomd_list | an array which contains recommendation items
id | the id of return object
name | the name of return object
score | the score of return object
sale_price | the sale_price of return object
category_code | the category code which item belongs to
goods_page_url | the goods_page_url of return object
goods_img_url | the goods_img_url of return object
msg | the major method text of the recommendation
msg_type | the major method type of the recommendation
msg_score | the score of major method
why | recommendation reason
ref_item_list | the reference items are used in recommendation process
rescore_tag_list | the rescore tags are used in recommendation process
group_id | the group_id of return object
field | the field of tag
value | the value of tag


### DHermes
#### Overview
DHermes is a distributed A/B testing application.  
It enables to evaluate **Online** recommendation methodologies **simultaneously**.

![](https://drive.google.com/uc?id=0B78KhWqVkVmtbDVkcFdlZGVwTE0)

#### RecAPI
If you want to call RecAPI directly, all you need to do just replace URL prefix 'apih' and 'hermes' with 'apir' and 'cupid', respectively,  
i.e.  
https://**apih**.venraas.tw/**hermes**/api/goods/rank =>
https://**apir**.venraas.tw/**cupid**/api/goods/rank 
