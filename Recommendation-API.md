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
Name| Description | default | Sample | Required
--- | --- | --- | --- | ---
token | the company id| | | v
page_type | [page type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-page-type)  | | "p", "cap" or "gop" ... | v
vensession | session id	| | | v
venguid	| global unique id | | |  v
device | [device type](https://github.com/VenRaaS/venraas-user-guide/wiki/Page-tagging#definition-of-device-type)  | | "pc", "mb" or "mbe" ... | | v
gid | goods id (goods code) | | | 
uid | customer id | | |
aid | algorithm id | | |
categ_code | category code | | |
category_le | category level | | |
w_categ_codes | white category code, the recommendation items must belong to the $w_categ_code | | | the code should belongs with the direct ancestor of the $categ_code
w_categ_codes_le | white category code level | | 
b_categ_codes | black category code, the recommendation items can't be derived from the $b_categ_code | | | 
b_categ_codes_le | black category code level | | 
topk | number of response objects | 15 | | 
geo_lat | Latitude of the device | | |
geo_lon | Longitude of the device | | |
checkout_list | checkout item list | | ["g3234744", "g4150596", "g4780830"] | 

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
Name| Description 
--- | --- 
recomd_id | recommendation log id  
recomd_list | an array which contains recommendation items
id | item (goods) id
name | item (goods) name
score | item (goods) ranking score
categ_code| the category code which item belongs to
method | the methodology of the recommendation 
why | recommendation reason
group_id | recommendation group