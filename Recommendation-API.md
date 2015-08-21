### TOC

### Input Format
#### Example
```
http://venraas.org/cupido/api/recomd/goods?gid=&uid=&page_type=&categ_code=&categ_le=&vensession=&venguid=&topk=&device_id=&token=GlaHquq0&
```

#### Parameters definition
Parameters | Description | Sample | Required
--- | --- | --- | ---
gid | Goods Code | | 
uid | Customer Number | |
page_type | p | {p, cap, gop, ...} |
categ_code | category code | |
categ_le | category level | |
w_categ_code | white list category code | |
w_categ_le | white list category level | |
vensession | session ID	| |
venguid	| globally unique identifier | |
topk | number of response goods object | |
device_id | recognition flag |	{1:PC, 2:Mobile} | |
geo_lat | Latitude of the device coordinates | |
geo_lon | Longitude of device coordinates | |
token | the company ID which is generated from VenRaaS | | v

### Output Format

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

#### Field definition
Field | Description 
--- | --- 
recomd_id | recommendation log id  
recomd_list | an array which contains recommendation items
id | item id
name | item name
score | item ranking score
categ_code | null
method | null
why | null
group_id | null
