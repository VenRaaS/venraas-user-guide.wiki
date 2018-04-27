### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json form](#examples---post-with-json-form)
    * [Portal page](#portal-page---rec_typeclickstream-rec_posp)
    * [Category page](#category-page---rec_typeclickstream-rec_poscap)
    * [Goods page](#goods-page---rec_typealsoview-rec_posgop)
  * [GET with URI parameters](#examples----get-with-uri-parameters)  
  * [Parameters definition](#parameters-definition)
* [Response format](#response-format)
* [DHermes](#dhermes)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtOHc0STJjR3g1Zk0)

### Request format
We recommend POST with Json form (parameters) for production recommendation requests and URI with GET method for testing. Not all recommendation options are available under URI request due to unstructured data presentation ability. 

#### Examples - POST with Json form
* `Content-Type: application/json` should be described in [http header](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields).

##### Basic

##### Portal page - rec_type="ClickStream", rec_pos="p"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"p",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01"
}
```

##### Category page - rec_type="ClickStream", rec_pos="cap"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"cap",
    "rec_type": "ClickStream",
    "categ_code":"32902",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01",
    "w_categ_info":[ { "code":"158" } ]
}
```


##### Goods page - rec_type="AlsoView", rec_pos="gop"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"gop",
    "rec_type":"AlsoView",
    "gid":"5509243",
    "categ_code":"310416",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01"
}
```

##### Advanced

##### Category page (Leaf) - rec_type="ClickStream", rec_pos="cap_leaf"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"cap_leaf",
    "rec_type": "ClickStream",
    "categ_code":"32902",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01",
    "w_categ_info":[ { "code":"158" } ]
}
```

##### Goods page (Click Stream) - rec_type="ClickStream", rec_pos="gop_cs"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"gop_cs",
    "rec_type":"ClickStream",
    "gid":"5509243",
    "categ_code":"310416",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01",
    "b_categ_info":[ { "code":"158" } ]
}
```

##### Search page - rec_type="ClickStream", rec_pos="sep"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"sep",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01"
}
```

#####  Order page - rec_type="ClickStream", rec_pos="orp"
```
POST
https://apih.venraas.tw/hermes/api/goods/rank

{
    "rec_pos":"orp",
    "rec_type": "ClickStream",
    "ven_session":"00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se",
    "ven_guid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"pc",
    "token":"${token_value}",
    "topk":10,
    "uid":"u01"
}
```

#### Examples -  GET with URI parameters

##### Portal page - rec_type="ClickStream", rec_pos="p"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=p&rec_type=ClickStream&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822&device=pc&token=${token_value}&topk=10&uid=w%2BTHTJbJd1uDNYJttgytCw==
```

##### Category page - rec_type="ClickStream", rec_pos="cap"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=cap&rec_type=ClickStream&categ_code=32902&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10&uid=
```

##### Category page (Leaf) - rec_type="ClickStream", rec_pos="cap_leaf"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=cap_leaf&rec_type=ClickStream&categ_code=32902&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10&uid=
```

##### Goods page - rec_type="AlsoView", rec_pos="gop"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=gop&rec_type=AlsoView&gid=5509243&categ_code=310416&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10
```

##### Goods page (Click Stream) - rec_type="ClickStream", rec_pos="gop_cs"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=gop_cs&rec_type=ClickStream&gid=5509243&categ_code=310416&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10
```

##### Search page - rec_type="ClickStream", rec_pos="sep"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=sep&rec_type=ClickStream&gid=5509243&categ_code=310416&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10
```

##### Order page - rec_type="ClickStream", rec_pos="orp"
```
GET
https://apih.venraas.tw/hermes/api/goods/rank?rec_pos=orp&rec_type=ClickStream&gid=5509243&categ_code=310416&ven_session=00032e56-3624-45e8-991a-7cf8602e1c45.api-group-pxc920170213.se&ven_guid=65dfae81-8161-45e4-8f0b-1a028d5d0b58.api-group-jnzg20151022&device=pc&token=${token_value}&topk=10
```



url encode: + => %2B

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
b_categ_info | black category code, the recommendation items can't be derived from the $b_categ_code | object array | | 
topk | number of response objects | number | 15 | 
geo_lat | Latitude of the device | number | |
geo_lon | Longitude of the device | number | |
device | [device type](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-device-type)  | string | | 
chk_items | checkout item | string array | | 
insert_dt | insert_dt for off-line testing, ex.2016-04-01T14:47:11.883 | string array | | 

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


### DHermes
#### Overview
DHermes is a distributed A/B testing application.  
It enables to evaluate **Online** recommendation methodologies **simultaneously**.

![](https://drive.google.com/uc?id=0B78KhWqVkVmtbDVkcFdlZGVwTE0)

#### Usage
All you need to do just replace URL prefix 'apir' and 'cupid' with 'apih' and 'hermes', respectively,  
i.e.  
https://**apir**.venraas.tw/**cupid**/api/goods/rank =>
https://**apih**.venraas.tw/**hermes**/api/goods/rank