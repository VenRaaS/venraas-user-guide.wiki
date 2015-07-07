### TOC
* [Overview](#Overview)
* [Include venraaspt javascript](#include-venraaspt-javascript)
* [Example of pages](#example-of-pages)
* [Venraas object](#venraas-object)
  * [Methods](#methods)
    * [init_uuid()](#init_uuid)
    * [tracking()](#tracking)
    * [ecTransaction()](#ectransaction)
  * [Parameters definition](#parameters-definition)
    * [autosend](#autosend)
    * [${action}](#$action)
* [Glossary of terms](#glossary-of-terms)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtX2tQMWo5b05NOEE)

### Include [venraaspt](#venraaspt) javascript
```
<script> 
(function() {
  var myVenraasLogs = function() {
    venraas.init_uuid();
    // callback, DO TRACKING LOG HERE ...
  };
  
  var venraas_dt= Math.floor(Date.now()/86400000);
  var venraas_script = document.createElement('script');
  venraas_script.type = 'text/javascript';
  venraas_script.src = ('https:' == document.location.protocol ? 'https://' :'http://') + 'libs.venraas.tw/js/venraaspt.min.js?_='+venraas_dt;
  venraas_script.async = true;
  venraas_script.onreadystatechange = myVenraasLogs;
  venraas_script.onload = myVenraasLogs;
  var head = document.getElementsByTagName('head')[0];
  head.appendChild(venraas_script);
})();
</script>
```

All methods invocation should be placed into callback function block, see as below.
```
var myVenraasLogs = function() {
  venraas.init_uuid();
  // DO TRACKING LOG HERE ...
};
```

### Example of pages

### Venraas object
The main object `venraas` consists of methods and properties for weblog tracking tasks.

It also provides UUID cookie setup, and is able to create one or multiple tracking and transaction (ecTransaction) logs on a single page.

#### Methods
##### init_uuid()
Creates a 3rd party cookie **UUID** under the domain of **venraas.tw**.

In order to access 3rd party cookie from your domain, this method creates an invisible `<iframe style="display: none;">`, and appends as a child of your page `<body>`.

###### Example
```
// default, append to <body>
venraas.init_uuid();

// or append to the object which is specified by id, e.g. append to <footer id=’web_footer’>
venraas.init_uuid(’web_footer’);
```

##### tracking()
Creates user behavior tracking log and sends to venraas log api service.

###### Invoking template
```
// create an ${action} log 
venraas.tracking('${action}|create',${key-value object});

// 於行為紀錄${action} 中另外再加入(add)其他參數
venraas.tracking('${action}|add',${key-value object});

// 於行為紀錄${action} 中加入一筆 推薦 id 紀錄
venraas.tracking('${action}|add_rec',{
'id':'${recomd id_#}', // 必要
'method':'${recomd method_#}', // Optional
'list':'${item_#};${item_#};${item_#};...' // Optional
});

// 指定送出行為紀錄${action} 至 venraas api service, 
venraas.tracking('${action}|send');

// 送出全部行為紀錄至 venraas api service
venraas.tracking('send');
```

###### Example

##### ecTransaction()


#### Parameters definition
##### autosend 
set as ${key-value object} form.

`'autosend':false`

the action won't be sent to server immediately until `venraas.tracking('send');` is executed.

`'autosend':true`

an action will be sent immediately once the action is created.

##### ${action}

Code | Name | Description
--- | --- | --- 
pageload | browsing general page | 瀏覽一般網頁
cartload | browsing shopping cart page | 瀏覽購物車網頁
orderload | browsing order/checkout page | 瀏覽結帳網頁
po | posting | 撰寫/發表內容
rep | replying | 回應內容
favadd | add item into favorite | 將商品加入最愛
favrm | remove item from favorite | 將商品從最愛移除
cartadd | add item into shopping cart | 將商品加入購物車
cartrm | remove item from shopping cart | 將商品從購物車移除
checkout | checkout order | 結帳行為
login | login page | 帳號登入
logout | logout page | 帳號登出

##### page_type

Code | Name | Description
--- | --- | --- 
p | portal | 網站入口首頁
cap | category page | 分類頁面
gop | good page | 單一商品頁面
scp | shopping cart page | 購物車頁面
orp | order/checkout page | 訂單頁面/交易頁面
edm | edm page | edm 頁面
login | login page | 帳號登入頁面
logout | logout page | 帳號登出頁面


### Glossary of terms
##### venraaspt
* venraas page tag, 代表 venraas 團隊開發的網頁追蹤碼(page tag).

















# API Definition:
## Initial Option: If you allow third party cookie to setting a small uuid string in client side from venraas service, then you can initial uuid in your portal page, like this:
<pre><code>
(function() { 
 
  var myVenraasCode = function() {
   // Here callback, do venraas log here
   venraas.init_uuid();
   ....
   ....};
...
</code></pre>
Or
<pre><code>
(function() { 
 
  var myVenraasCode = function() {
   // Here callback, do venraas log here
   venraas.init_uuid("bt_0_192_01_e1");
   ....
   ....};
...
</code></pre>
a hidden iframe will append on html body as a child, or your specific html tag which id='bt_0_192_01_e1'.

## (A)create : Create a defined action log with data of key-value object. 
`venraas.tracking('${action}|create',${key-value object});`

If you dont want to sent log automatically, the ${key-value object} should like this:
`{
'autosend':false,
....
}`

## (B)add: Add other key-value pairs for ${action} log 
`venraas.tracking('${action}|add',${key-value object});`

## (C) add_rec: A page could have more than one recom'd list, you can add each recom'd information by this way:
```
venraas.tracking('${action}|add_rec',{
'id':'${recomd id_#}',
'method':'${recomd method_#}',
'list':'${item_#};${item_#};${item_#};...'
});
```

## (D) send: If your autosend config is false, you can use 'send' to submit a log by yourself. 
submit the ${action} log: 

`venraas.tracking('${action}|send');`

OR 

submit all logs:

`venraas.tracking('send');`

## (E) ecTransaction: create the transaction and item list for a log
add the transaction for ${action} log

```
venraas.ecTransaction('${action}|add',{
'id':'${action id if exists}'
});
```
add more than one products/goods into this transaction.
```
venraas.ecTransaction('${action}|add_item',{
'id':'${product/goods id}',
'rec':'${click product/goods from recommendation id}', 
'method':'${method of recommendation id}'
});
```

# Usage:
## (1)for main page without recommendation logs
### (1-1)Create a main page log and auto. send it.
```
venraas.tracking('pageload|create',{
'uid':'${client id}', 
'cc_session':'${ session}',
'cc_guid':'${global unique id}',
'page_type':'p',
'device':'${device type}',
'web':'${web service id}'
});
```

### (1-2)Create a main page log 
```
venraas.tracking('pageload|create',{
'autosend':false,
'uid':'${client id}', 
'cc_session':'${session}',
'cc_guid':'${global unique id}',
'page_type':'p'
});
```
### and add another key-value , 
```
venraas.tracking('pageload|add',{
'device':'${device type}',
'web':'${web service id}'
}
);
```

### then send it. 
```
venraas.tracking('pageload|send');
```


## (2)for main page with recommendation logs
### Create a main page log 
```
venraas.tracking('pageload|create',{
'autosend':false,
'uid':'${client id}', 
'cc_session':'${session}',
'cc_guid':'${global unique id}',
'page_type':'p',
'device':'${device type}',
'web':'${web service id}'
});
```
### and add two recommendation ids, 
```
venraas.tracking('pageload|add_rec',{
'id':'${recomd id_1}',
'method':'${recomd method_1}',
'list':'${item_1};${item_2};${item_3};...'
});

venraas.tracking('pageload|add_rec',{
'id':'${recomd id_2}',
'method':'${recomd method_2}',
'list':'${item_4};${item_5};${item_6};...'
});
```
### then send it. 
```
venraas.tracking('pageload|send');
```

## (3)for category page
### Create a category page log and auto. send it.
```
venraas.tracking('pageload|create',{
'uid':'${client id}',
'cc_session':'${session}',
'cc_guid':'${ global unique id}',
'page_type':'cap',
'categ_code':'${category id}',
'device':'${device type}',
'web':'${web service id}'
});
```

## (4)for product/good's page
### Create a product/good's page log and auto. send it.
```
venraas.tracking('pageload|create',{
'autosend':false,
'uid':'${client id}',
'cc_session':'${session}',
'cc_guid':'${global unique id}',
'page_type':'gop',
'categ_code':'${category id}',
'gid':'${product/goods id}',
'from_rec':'${this page is from referrer page’s recommendation id}',
'device':'${device type}',
'web':'${web service id}'
});

venraas.tracking('pageload|add_rec',{
'id':'${recomd id_1}',
'method':'${recomd method_1}',
'list':'${item_1};${item_2};${item_3};...'
});

venraas.tracking('pageload|send');

```

## (5)for the button of adding item into shopping cart
### Create a log for clicking the button to add a product/good into shopping cart. Then auto. send it.
```
venraas.tracking('cartadd|create',{
'uid':'${client id}',
'cc_session':'${session}',
'cc_guid':'${global unique id}',
'page_type':'${this page type}',
'categ_code':'${category id}',
'gid':'${product/goods id}',
'from_rec':'${this page is from referrer page’s recommendation id}',
'device':'${device type}',
'web':'${web service id}'
});
```

## (6)for shopping cart page
### Create a shopping cart page log and
```
venraas.tracking('cartload|create',{
'autosend':false,
'uid':'${client id}',
'cc_session':'${session}',
'cc_guid':'${global unique id}',
'page_type':'scp',
'device':'${device type}',
'web':'${web service id}'
}
);
```
### add the transaction for cart log
```
venraas.ecTransaction('cartload|add',{
'id':'${cart id if exists}'
});
```
### add a product/goods into this transaction.
```
venraas.ecTransaction('cartload|add_item',{
'id':'${product/goods id}', 
'rec':'${click product/goods from recommendation id}', 
'method':'${method of recommendation id}'
}
);
```
### then send it. 
```
venraas.tracking('cartload|send');
```

## (７)for order(checkout finished ) page
### Create an order page log and
```
venraas.tracking('orderload|create',{
'autosend':false,
'uid':'${client id}',
'cc_session':'${client session}',
'cc_guid':'${global unique id}',
'page_type':'orp',
'device':'${device type}',
'web':'${web service id}'
}
);
```
### add the transaction for order log
```
venraas.ecTransaction('orderload|add',{
'id':'${order id if exists}'
});
```
### add a product/goods into this transaction.
```
venraas.ecTransaction('orderload|add_item',{
'id':'${product/goods id}',
'rec':'${click product/goods from recommendation id}', 
'method':'${method of recommendation id}'
});
```
### then send it. 
```
venraas.tracking('orderload|send');
```