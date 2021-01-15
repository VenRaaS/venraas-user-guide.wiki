### TOC
* [Overview](#overview)
* [Quickstart](#quickstart)
  * [Include venraaspt javascript](#include-venraaspt-javascript)
  * [Set up behavioral tracking (examples guide)](#set-up-behavioral-tracking-guide-examples)
    * [Basic](#basic)
      * [general page visited with auto send](#general-page-with-auto-send-自動送出訪客瀏覽一般頁面)
      * [general page visited with manual send](#general-page-with-manual-send-手動送出訪客瀏覽一般頁面)
      * [send recomd_fields separately from pageload](#send-recomd_fields-separately-from-pageload-獨立送出推薦呼叫之記錄)
      * [shopping cart page visited](#shopping-cart-page-visited-訪客瀏覽購物車頁面)
      * [checkout completely](#checkout-completely-訪客結帳完成)
    * [Advanced](#advanced)
      * [add an item to shopping cart](#add-an-item-to-shopping-cart-訪客將商品加入購物車)
      * [remove an item from shopping cart](#remove-an-item-from-shopping-cart-訪客將商品移除購物車)
      * [add an item to favorites](#add-an-item-to-favorites-訪客將商品加入最愛)
      * [remove an item from favorites](#remove-an-item-from-favorites-訪客將商品移除最愛)
* [Venraas object](#venraas-object)
  * [Methods](#methods)
    * [init()](#init)
    * [tracking()](#tracking)
    * [ecTransaction()](#ectransaction)
  * [Parameters definition](#parameters-definition)
    * [autosend](#autosend)
    * [${action}](#definition-of-action)
    * [${page type}](#definition-of-page-type)
    * [${device type}](#definition-of-device-type)
    * [${category level}](#definition-of-category-level)
* [Glossary of terms](#glossary-of-terms)

### Overview
![](https://storage.googleapis.com/venraas-github/img/raas_ubt.PNG)

### Quickstart
1. Library installation and initialization - [include venraaspt javascript](#include-venraaspt-javascript)
2. Set up tracking actions - [set up behavioral tracking (examples guide)](#set-up-behavioral-tracking-guide-examples)

#### Include [venraaspt](#venraaspt) javascript
此處提供一個基本的方式自動判斷http or https 連線引入連結. 非同步載入完成後執行 function 'myVenraasLogs' 進行log資料的設定與傳送, 建議可將段程式碼嵌入在網站的 `<body>` 尾端. (又或者可依照您自行習慣的方式引入 venraaspt 的 javascript)
```
<script> 
(function() {
  var myVenraasLogs = function() {
    try{
      venraas.init({'domainName':'.yoursite.com.tw','token':'a given token by venraas'});  //init() is Required for each page loading

      // DO TRACKING LOG HERE ...
      venraas.tracking('pageload|create',{
        'uid':'${client id}', 
        ...
      });
    }catch(e){}
  };
  try{
    var venraas_dt= Math.floor((new Date()).getTime()/86400000);
    var venraas_script = document.createElement('script');
    venraas_script.type = 'text/javascript';
    venraas_script.src = 'https://libs.venraas.tw/js/current/venraaspt.min.js?_='+venraas_dt;
    venraas_script.async = true;

    // Handle Script loading
    var venraas_script_done = false;
    venraas_script.onload = venraas_script.onreadystatechange = function() {
     if ( !venraas_script_done && (this.readyState === "loaded" || this.readyState === "complete" || !this.readyState) ) {
        venraas_script_done = true;
        myVenraasLogs(); 
        venraas_script.onload = venraas_script.onreadystatechange = null;
      }
    };

    var head = document.getElementsByTagName('head')[0];
    if(head){  
      head.appendChild(venraas_script);
    }

  }
  catch(e){}
  
})();
</script>
```

All methods invocation should be placed into callback function block, see as below.
```
var myVenraasLogs = function() {
  venraas.init({'domainName':'.yoursite.com.tw','token':'a given token by venraas'});
  // DO TRACKING LOG HERE ...
};
```

#### Set up behavioral tracking (guide examples)
##### Basic
###### general page with auto send (自動送出訪客瀏覽一般頁面)
`categ_le`, `page type`, `device type` 參數定義參照 [${category level}](#definition-of-category-level) ,[${page type}](#definition-of-page-type) , [${device type}](#definition-of-device-type)
``` 
venraas.tracking('pageload|create',{
  'uid':'${client id}',               //Require if user login
  'cc_session':'${ session}',         //Optional
  'cc_guid':'${global unique id}',    //Optional
  'categ_le':'${category level}',     //Optional
  'categ_code':'${category id}',      //Require in goods page and category page
  'gid':'${product/goods id}',        //Require in goods page
  'from_rec':'${this page is from referrer page’s recommendation id}', //Require for evaluation
  'page_type':'${page type}',         //Require for evaluation
  'device':'${device type}',          //Require for device evaluation
  'web':'${web service id}',           //Optional
  'keyword":'${keyword string}'     //Require in search page and goods page
});

```

###### general page with manual send (手動送出訪客瀏覽一般頁面)
如果**額外加入推薦欄位**的資訊, 請建立log時先將['autosend':false](#autosend)豎立起來, 
後續接著可如下示意的for迴圈中加入所有推薦欄位的資訊.
``` 
//If the page has recom'd fields,  and you want to log what recom'd info was provided,
//set 'autosend':false
//and add recom'd info 
venraas.tracking('pageload|create',{
  'autosend':false,
  'uid':'${client id}',               //Require if user login
  'cc_session':'${ session}',         //Optional
  'cc_guid':'${global unique id}',    //Optional
  'categ_le':'${category level}',     //Optional
  'categ_code':'${category id}',      //Require in goods page and category page
  'gid':'${product/goods id}',        //Require in goods page
  'from_rec':'${this page is from referrer page’s recommendation id}', //Require for evaluation
  'page_type':'${page type}',         //Require for evaluation
  'device':'${device type}',          //Require for device evaluation
  'web':'${web service id}'           //Optional
  'keyword":'${keyword string}'     //Require in search page and goods page
});

for (var recomd_field in recomd_fields) {
  venraas.tracking('pageload|add_rec',{
    'rec':'${recomd id}',                  //Require if you don't send 'reccall' log
    'rec_name':'${recomd_field name}',     //Optional
    'list':'${goods id},${goods id},...'   //Optional
  });
}

//Don't forget to send the log in final
//最後記得送出log.
venraas.tracking('pageload|send');
```
###### send recomd_fields separately from pageload (獨立送出推薦呼叫之記錄)
```
venraas.tracking('reccall|create',{
  'autosend':false,
  'uid':'${client id}',               //Require if user login
  'cc_session':'${ session}',         //Optional
  'cc_guid':'${global unique id}',    //Optional
  'categ_le':'${category level}',     //Optional
  'categ_code':'${category id}',      //Require in goods page and category page
  'gid':'${product/goods id}',        //Require in goods page
  'page_type':'${page type}',         //Require for evaluation
  'device':'${device type}',          //Require for device evaluation
  'web':'${web service id}'           //Optional
});

for (var recomd_field in recomd_fields) {
  venraas.tracking('reccall|add_rec',{
    'rec':'${recomd id}',                  //Require
    'rec_name':'${recomd_field name}',     //Optional
    'list':'${goods id},${goods id},...'   //Optional
  });
}

venraas.tracking('reccall|send');
```

###### shopping cart page visited (訪客瀏覽購物車頁面)
```
venraas.tracking('cartload|create',{
  'autosend':false,
  'uid':'${client id}',            //Require
  'cc_session':'${session}',       //Optional
  'cc_guid':'${global unique id}', //Optional
  'page_type':'scp',          
  'device':'${device type}',       //Require for device evaluation
  'web':'${web service id}'        //Optional
});

//填入購物車編號, 如果沒編號則留空值
venraas.ecTransaction('cartload|add',{
  'id':'${cart id}'               //Require if cart id exist Or let it be blank like this( 'id':'')
});

for(var item in items){
  venraas.ecTransaction('cartload|add_item',{
    'id':'${product/goods id}',         //Require
    'from_rec':'${recommendation id_1},${recommendation id_2},...',  // Optional, Ref PS.If you don't record values 
    'rec_name':'${name of recommendation field}'                     // Optional
  });
}

venraas.tracking('cartload|send');
```

PS. If you don't record the value of 'from_rec' in .ecTransaction(), we suggest you record [add an item to shopping cart](#add-an-item-to-shopping-cart-訪客將商品加入購物車) action.

###### checkout completely (訪客結帳完成)
```
venraas.tracking('checkout|create',{
  'autosend':false,
  'uid':'${client id}',            //Require
  'cc_session':'${ session}',      //Optional
  'cc_guid':'${global unique id}', //Optional
  'page_type':'orp',
  'device':'${device type}',       //Require for device evaluation
  'web':'${web service id}'        //Optional
});

venraas.ecTransaction('checkout|add',{
  'id':'${order id}'     //Require
});

for(var item in items){
  venraas.ecTransaction('checkout|add_item',{
    'id':'${product/goods id}',    //Require
    'from_rec':'${recommendation id_1},${recommendation id_2},...',  // Optional, Ref PS.If you don't record values 
    'rec_name':'${name of recommendation field}'                     // Optional
  });
}

venraas.tracking('checkout|send');
```
PS. If you don't record the value of 'from_rec' in .ecTransaction(), we suggest you record [add an item to shopping cart](#add-an-item-to-shopping-cart-訪客將商品加入購物車) action.

##### Advanced

######  add an item to shopping cart (訪客將商品加入購物車)
```
venraas.tracking('cartadd|create',{
  'uid':'${client id}',               //Require if user login
  'cc_session':'${session}',          //Optional
  'cc_guid':'${global unique id}',    //Optional
  'gid':'${product/goods id}',        //Require 
  'sub_gid':'${goods id},${goods id},...',   //Optional
  'from_rec':'${this page is from referrer page’s recommendation id}'   //Require
  'device':'${device type}',          //Require for device evaluation
});
```

######  remove an item from shopping cart (訪客將商品移除購物車)
```
venraas.tracking('cartrm|create',{
  'uid':'${client id}',
  'cc_session':'${session}',
  'cc_guid':'${global unique id}',
  'categ_code':'${category id}',
  'gid':'${product/goods id}',
  'from_rec':'${this page is from referrer page’s recommendation id}'
  'device':'${device type}',          //Require for device evaluation
});
```

######  add an item to favorites (訪客將商品加入最愛)
```
venraas.tracking('favadd|create',{
  'uid':'${client id}',
  'cc_session':'${session}',
  'cc_guid':'${global unique id}',
  'categ_code':'${category id}',
  'gid':'${product/goods id}',
  'from_rec':'${this page is from referrer page’s recommendation id}'
  'device':'${device type}',          //Require for device evaluation
});
```

######  remove an item from favorites (訪客將商品移除最愛)
```
venraas.tracking('favrm|create',{
  'uid':'${client id}',
  'cc_session':'${session}',
  'cc_guid':'${global unique id}',
  'categ_code':'${category id}',
  'gid':'${product/goods id}',
  'from_rec':'${this page is from referrer page’s recommendation id}'
  'device':'${device type}',          //Require for device evaluation
});
```

### Venraas object
The main object `venraas` consists of methods and properties for weblog tracking tasks.

It also provides UUID cookie setup, and is able to create one or multiple tracking and transaction (ecTransaction) logs on a single page.

#### Methods
##### init()
Creates a 3rd party cookie **venguid** under the domain of **venraas.tw**. And it also creates first party cookie **vensession**, **venguid** under your domain.
In order to access 3rd party cookie from your domain in browser, this method creates an invisible `<iframe style="display: none;">`, and appends as a child of your page `<body>`.

###### Example
```
// default, append to <body>
// your website may be cross more than one sub-domain name, specify your domain name for venraas.
venraas.init({'domainName':'.yoursite.com.tw','token':'a given token by venraas'});

// or append to the object which is specified by id, e.g. append to <footer id=’web_footer’>
venraas.init({'domainName':'.yoursite.com.tw', 'tagID':'web_footer','token':'a given token by venraas'});

```

##### tracking()
Creates user behavior tracking log and sends to venraas log api service.

###### Invoking template
venraas.tracking 函式是依據定義[${action}](#definition-of-action) 來建立不同類型的使用者行為紀錄.
```
// create an ${action} log 
venraas.tracking('${action}|create',${key-value object});

// 於行為紀錄${action} 中另外再加入(add)其他參數
venraas.tracking('${action}|add',${key-value object});

// 於行為紀錄${action} 中加入一筆 推薦 id 紀錄
venraas.tracking('${action}|add_rec',{
    'rec':'${recomd id}',                  //Require
    'rec_name':'${recomd_field name}',     //Optional
    'list':'${goods id},${goods id},...'   //Optional
  });
}

// 指定送出行為紀錄${action} 至 venraas api service, 
venraas.tracking('${action}|send');

// 送出全部行為紀錄至 venraas api service
venraas.tracking('send');
```

##### ecTransaction()

###### Invoking template
```
// 附加 交易紀錄 於 行為紀錄${action} 中
venraas.ecTransaction('${action}|add', {
  'id':'${action id if exists}' // 購物車狀態為可為空值('id':'')，訂單狀態為必要值
});

// 加入一項 物品(item) 至 交易紀錄 中 
venraas.ecTransaction('${action}|add_item', {
  'id':'${product/goods id}',                                  // Require
  'from_rec':'${click product/goods from recommendation id}',  // Optional
  'rec_name':'${name of recommendation field}'                 // Optional
});
```

#### Parameters definition
##### autosend
`'autosend':true` (default)

an action will be sent immediately once the action is created.

`'autosend':false`

the action won't be sent to server immediately until `venraas.tracking('send');` is executed.

##### definition of action

Code | Name | Description | Require
--- | --- | --- | ---
pageload | browsing general page | 瀏覽一般網頁 | V
cartload | browsing shopping cart page | 瀏覽購物車網頁 | V
orderload | browsing order/checkout page | 瀏覽結帳網頁
reccall | log recomd_id into the field of \"now_rec\" | 記錄本次推薦ID | V 
po | posting | 撰寫/發表內容 |
rep | replying | 回應內容 |
favadd | mark an item as favorite | 將商品標記為喜愛 | 
favrm | remove item from favorite set | 將商品移從喜愛標記 | 
unfavadd | mark an item as unfavorite | 將商品標記為不喜愛 |
unfavrm | remove item from unfavorite set | 將商品移除不喜愛標記 |
follow | follow an item | 將商品加入追蹤清單 |
followrm | remove an item from following list | 將商品從追蹤清單移除 |
cartadd | add item into shopping cart | 將商品加入購物車 | V
cartrm | remove item from shopping cart | 將商品從購物車移除 |
checkout | checkout order | 結帳行為 | V
login | login page | 帳號登入 |
logout | logout page | 帳號登出 |

##### definition of page type

Code | Name | Description | Require
--- | --- | --- | ---
p | portal | 網站入口首頁 | V
hap | hall page | 各大館的首頁 |
cap | category page | 分類頁面 | V
gop | good page | 單一商品頁面 | V
scp | shopping cart page | 購物車頁面 | V
orp | order/checkout page | 訂單結帳完成頁 | V
edm | edm page | edm 頁面 |
sep | search page | 搜尋頁面 | 
login | login page | 帳號登入頁面 | 
logout | logout page | 帳號登出頁面 |


##### definition of device type

Code | Name | Description 
--- | --- | --- 
pc | page view for PC browser | 電腦 
mb | page view for mobile browser | 手機 
mbe | page view for app's mobile embed browser | 手機app 嵌入式網頁
tb | page view for tablet browser | 平板
tbe | page view for tablet app's embed browser | 平板app 嵌入式網頁

##### definition of category level

其值定義為正整數 1, 2, 3, 4.....此分類所屬階層，
Explain：1=大/2=中/3=小/…以此類推由大而小。
譬如分類編號 78978 所屬階層為第二層 :
```
 ...
  'categ_le':'2'
  'categ_code':'78978'
 ...
```

### Glossary of terms
##### venraaspt
* venraas page tag, 代表 venraas 團隊開發的網頁追蹤碼(page tag).