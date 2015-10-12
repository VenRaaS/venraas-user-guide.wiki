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
#### Examples
##### POST with Json form
```
POST
https://venraas.org/cupido/api/recomd/goods

{  
    "gid":"3951090",
    "uid":"u00101",
    "page_type":"gop",
    "categ_code":"c225319",
    "vensession":"6c84fb90-12c4-11e1-840d-7b25c5ee775a",
    "venguid":"550e8400-e29b-41d4-a716-446655440000",
    "device":"pc",
    "token":"GlaHquq0"
}
```

##### GET with URI parameters
```
GET
https://venraas.org/cupido/api/recomd/goods?gid=3951090&uid=u00101&page_type=gop&categ_code=c225319&vensession=6c84fb90-12c4-11e1-840d-7b25c5ee775a&venguid=550e8400-e29b-41d4-a716-446655440000&device_id=1&token=GlaHquq0
```


#### Parameters definition
Name| Description | Json type | Default | Required
--- | --- | --- | --- | ---
token | the company id| string | | v
page_type | [page type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-page-type)  | string | | v
vensession | session id	| string | | v
venguid	| global unique id | string | |  v
device | [device type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-device-type)  | string | | | v
gid | goods id (goods code) | string | | 
uid | customer id | string | |
aid | algorithm id | string | |
categ_code | category code | string | |
categ_le | category level | string | |
w_categ_codes | white category code, the recommendation items must belong to the $w_categ_code | string array | | the code should belongs with the direct ancestor of the $categ_code
w_categ_code_les | white category code level | string array | | 
b_categ_codes | black category code, the recommendation items can't be derived from the $b_categ_code | string array | | 
b_categ_code_les | black category code level | string array | |
topk | number of response objects | number | 15 | 
geo_lat | Latitude of the device | number | |
geo_lon | Longitude of the device | number | |
chk_items | checkout item | string array | | 
algo_id | algorithm id (overwrite page_type) | string | |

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
 | categ_code| the category code which item belongs to
 | method | the methodology of the recommendation 
 | why | recommendation reason
 |group_id | recommendation group