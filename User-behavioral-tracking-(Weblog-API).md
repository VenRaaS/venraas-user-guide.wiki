### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json-like form](#examples---post-with-json-like-form)
    * [Pageload](#pageload-log-take-gop-page-as-example)
    * [Reccall](#reccall-log-send-after-recommendation-call)
    * [Cartadd](#cartadd-log)
    * [Cartload](#cartload-log)
    * [Checkout](#checkout-log)
  * [Fields definition](#fields-definition)
* [Response](#response)

### Overview
![](https://storage.googleapis.com/venraas-github/img/raas_ubt.PNG)

### Request format
We recommend POST with Json form (parameters) for production recommendation requests and URI with GET method for testing. 

#### Examples - POST with Json like form
* `content-type:application/x-www-form-urlencoded` should be described in [http header](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields).

###### Pageload log (Take gop page as example)
```
POST
https://apid.venraas.tw/venapis/log

pageload={
    "action":"pageload",
    "uid":null,
    "ven_session":"d26d3597-143d-4325-a83b-e61b078acde3.api-group-vhzt20170816.se",
    "ven_guid":"db0e0f1f-8d42-459c-ab80-0933a069710d.api-group-vhzt20170425",
    "categ_le":null,
    "categ_code":"1901800242",
    "gid":"3711649",
    "from_rec":"promote03_normal_1502905333_4340477",
    "page_type":"gop",
    "device":"pc",
    "web":null,
    "para":"?i_code=4474525&cid=recitri&oid=BfM&recomd_id=promote03_normal_1502905333_4340477",
    "uri":"/goods/GoodsDetail.jsp",
    "client_host":".sampleec.com.tw",
    "token":"xVtZLw5p4n",
    "tophost":"www.sampleec.com.tw",
    "referrer":"",
    "keyword":"保溫杯",
    "client_tzo":-480,
    "client_utc":1502853234140,
    "cc_guid":"201704242347055333a8c010adf1bb",
    "cc_session":"201708161300423033a8c00c99e2c9",
    "app_version":"1.2",
    "now_rec":[
        {
            "rec":"promote02_normal_1502905339_4146139"
        }
    ]
}
```

###### Reccall log (Send after Recommendation Call)
```
POST
https://apid.venraas.tw/venapis/log

reccall={
    "action":"reccall",
    "token":"xVtZLw5p4n",
    "page_type":"gop",
    "gid":"3711649",
    "device":"pc",
    "ven_guid":"90a2cf0c-d3d7-4347-8de6-ba92ff346110.instance-group-venapi-hknr20180108",
    "ven_session":"69120688-ea5c-470b-a2bd-48f767667a90.instance-group-venapi-09mb20180312.se",
    "client_utc":1502877164433,
    "now_rec":[
        {
            "rec":"recomd-api-76bq_normal_1520877021_0001",
            "rec":"recomd-api-76bq_normal_1520877021_0002"
        }
    ]
}
```

###### Cartadd log
```
POST
https://apid.venraas.tw/venapis/log

cartadd={
    "action":"cartadd",
    "uid":null,
    "cc_session":"",
    "cc_guid":"",
    "gid":"4474525",
    "sub_gid":"",
    "from_rec":"promote02_normal_1502907732_4247497",
    "device":"pc",
    "para":"?i_code=4474525&cid=recitri&oid=BfM&recomd_id=promote02_normal_1502907732_4247497",
    "uri":"/goods/GoodsDetail.jsp",
    "client_host":".sampleec.com.tw",
    "token":"xVtZLw5p4n",
    "tophost":"www.sampleec.com.tw",
    "referrer":"https://www.sampleec.com.tw/servlet/CartServlet?order_method=4474525&status=",
    "client_tzo":-480,
    "client_utc":1502877164433,
    "ven_guid":"db0e0f1f-8d42-459c-ab80-0933a069710d.api-group-vhzt20170425",
    "ven_session":"d26d3597-143d-4325-a83b-e61b078acde3.api-group-vhzt20170816.se",
    "cc_guid":"201704242347055333a8c010adf1bb",
    "cc_session":"201708161300423033a8c00c99e2c9",
    "app_version":"1.2"
}
```

###### Cartload log
```
POST
https://apid.venraas.tw/venapis/log

cartload={
    "action":"cartload",
    "uid":"123",
    "cc_session":"",
    "cc_guid":"",
    "categ_le":null,
    "categ_code":null,
    "page_type":"scp",
    "device":"pc",
    "web":null,
    "para":"?cart_name=ec10&cid=memb&oid=cart",
    "uri":"/servlet/NewCampaignServlet",
    "client_host":".sampleec.com.tw",
    "token":"xVtZLw5p4n",
    "tophost":"www.sampleec.com.tw",
    "referrer":"https://www.sampleec.com.tw/goods/GoodsDetail.jsp?i_code=5095502",
    "client_tzo":-480,
    "client_utc":1507807279326,
    "ven_guid":"db0e0f1f-8d42-459c-ab80-0933a069710d.api-group-vhzt20170425",
    "ven_session":"d26d3597-143d-4325-a83b-e61b078acde3.api-group-vhzt20170816.se",
    "cc_guid":"201704242347055333a8c010adf1bb",
    "cc_session":"201708161300423033a8c00c99e2c9",
    "app_version":"1.2",
    "trans_i":{
        "id":"","ilist":[
            {
                "id":"5648340"
            }
        ]
    }
}
```

###### Checkout log
```
POST
https://apid.venraas.tw/venapis/log

checkout={
    "action":"checkout",
    "uid":"123",
    "cc_session":"",
    "cc_guid":"",
    "categ_le":null,
    "categ_code":null,
    "page_type":"orp",
    "device":"pc",
    "web":null,
    "para":"",
    "uri":"/checkout/Result",
    "client_host":".sampleec.com.tw",
    "token":"xVtZLw5p4n",
    "tophost":"www.sampleec.com.tw",
    "referrer":"https://www.sampleec.com.tw/checkout/processCheckOutInfo",
    "client_tzo":-480,
    "client_utc":1507807279326,
    "ven_guid":"db0e0f1f-8d42-459c-ab80-0933a069710d.api-group-vhzt20170425",
    "ven_session":"d26d3597-143d-4325-a83b-e61b078acde3.api-group-vhzt20170816.se",
    "cc_guid":"201704242347055333a8c010adf1bb",
    "cc_session":"201708161300423033a8c00c99e2c9",
    "app_version":"1.2",
    "trans_i":{
        "id":"20180903000001","ilist":[
            {
                "id":"5648340"
            }
        ]
    }
}
```

### Fields Definition
Details please refer [VenRaaS Weblog Schema](https://docs.google.com/spreadsheets/d/1is3MKJqwfiAenJNy767pPARWthATkGU1M-i7qttyHdE/edit?usp=sharing)

### Response
`Http Response Body Message: "(空值回傳)"`