### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json like form](#examples---post-with-json-like-form)
    * [Pageload](#pageload-log-take-gop-page-as-example)
    * [Reccall](#Reccall-log)
    * [Cartadd](#cartadd-log)
    * [Cartload](#Cartadd-log)
    * [Checkout](#Cartadd-log)
  * [GET with URI parameters](#examples----get-with-uri-parameters)  
  * [Parameters definition](#parameters-definition)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtVXlWT1JJamtteFE)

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