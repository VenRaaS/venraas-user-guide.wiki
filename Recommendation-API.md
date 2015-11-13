### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json form](#post-with-json-form)
  * [GET with URI parameters](#get-with-uri-parameters)  
  * [Parameters definition](#parameters-definition)
* [Response format](#response-format)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtNmY4eE1tckVYT0E)

### Request format
We recommend apply Json with POST method for production recommendation requests and URI with GET method for testing. Not all recommendation options are available under URI request due to non-struct data presentation ability. 

#### Examples
##### POST with Json form

```
POST
https://apir.venraas.tw/cupid/api/goods/rank

{
    "page_type":"p",
    "venguid":"c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822",
    "device":"pc",
    "token":"5guOvNnKn2",
    "b_categ_info":[  
        {  
            "code":"314114"
        },
        {  
            "code":"312416"
        }
    ]
}
```

##### GET with URI parameters
```
GET
https://apir.venraas.tw/cupid/api/goods/rank?page_type=p&venguid=c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822&device=pc&token=5guOvNnKn2&topk=15
```


#### Parameters definition
Name| Description | Json type | Default | Required
--- | --- | --- | --- | ---
token | the company id| string | | v
page_type | [page type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-page-type)  | string | | v
venguid	| global unique id | string | |  v
vensession | session id	| string | | 
uid | customer id | string | |
gid | goods id (goods code) | string | | 
categ_code | category code | string | | 
fea_id | feature id (overwrite page_type) | string | |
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
            "categ_code":null,
            "method":null,
            "why":null,
            "group_id":null
        },
        {  
            "id":2427235,
            "name":"【wenstom】microUSB/USB雙頭 32G 手機隨身碟/雙頭碟",
            "score":0.0,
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
 | categ_code | the category code which item belongs to
 | goods_url | the goods page url 
 | img_url | goods image url
 | method | the methodology of the recommendation 
 | why | recommendation reason
 | group_id | recommendation group






### Recommendation log
#### Format
* delimiters
  * field - ';'
  * line - '\n'

* field names:
recomd_id; uid; gid; categ_code; recomd_list; recomd_group_id; recomd_method; recomder_id; web; ven_session; ven_guid; log_datetime; device; coords_lat; coords_lon; order_no; row_id

* recomd log example:
[INFO ][2015-11-13 09:47:31] RecomdLogger -	LocalCupido_p_1447408051_1; uid; gid; categ_code; 4635593,4908221,4800264,4880216,4846079,4686982,4925754,4886227,4153690,4157384,3950885,3950874,4908160,4653232,4745262; recomd_group_id; TP_CS,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G,TP_G; LocalCupido_p; web; ven_session; c4539880-71cb-4ac2-8720-890651b8a10a.api-group-n9t320150822; 2015-11-13T09:47:31.292; device; coords_lat; coords_lon; order_no; row_id

* recomd_id = ${ip}_${recomder_id}_${serialNum}
  * ${ip}
decimal number in terms of the last byte (IPv4)
  * ${recomder_id}
half MD5 of space string concatenation of traffic_t, page_t, url and grpKey
  * ${serialNum}
string concatenation of epochTime and an non-duplicate increment number