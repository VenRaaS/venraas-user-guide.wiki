### TOC
* [Overview](#overview)
* [GTM setting steps](#gtm-setting-steps)
  * [Step 0: Create GTM Account](#step-0-create-gtm-account)
    * [Step 0-0: gtm帳戶(account)和容器(container)](#step-0-0-gtm帳戶account和容器container)
    * [Step 0-1: Install GTM Codes in WebSite](#step-0-1-install-gtm-codes-in-website)
  * [Step 1: Create/Import Container](#step-1-createimport-container)
  * [Step 2: Customize js codes](#step-2-customize-js-codes)
    * [Step 2-1: 調整 GTM Tags 程式碼取得主要變數（例如：uid, category…）](#step-2-1-調整-gtm-tags-程式碼取得主要變數例如uid-category)
    * [Step 2-2: 加入 js codes 在電商各相關網頁（例如：首頁、商品頁…）](#step-2-2-加入-js-codes-在電商各相關網頁例如首頁商品頁)
  * [Step 3: Publish & Testing](#step-3-publish--testing)
* [Terminology](#terminology)

### Overview
* Objective: </p>
    介紹簡單三大步驟和流程架構，利用 [GTM](https://tagmanager.google.com/) 埋碼 RaaS Tracking Log 和 推薦 API，目的是可以依照文件的説明流程快速完成推薦API的整合測試。
* Audience: </p> 
    以電商角度出發可以沿用既有的 GTM 匯入 VenRaaS PageTag，或是如果希望透過 javascript RESTful API 呼叫 VenRaaS 的話，請參考 [VenRaaS User-Guide:User behavioral tracking (Page tagging)](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging))。

![](https://storage.googleapis.com/venraas-github/img/raas_ubt.PNG)
### GTM Setting Steps
![](https://storage.googleapis.com/venraas-github/img/setupGTMforVenraasPageTag.png)
#### Step 0: Create GTM Account

* Objective：建議一個 GTM 帳號，第一次建立 GTM Account 時會同時要求建立一個 Container ，並取得一個唯一的Container ID
    - 如果已經建立好 GTM 帳號的話，可以直接到 Step 1

##### Step 0-0: gtm帳戶(account)和容器(container):
  * 使用者若是沒有 GTM帳戶，就需要建立帳戶和容器 (ref)
  * 新增帳戶(account)時，一定要新增一組容器(container)，一個帳號可以有多組容器.
![](https://storage.googleapis.com/venraas-github/img/createcontaineraccount.png)
   </p>  建立帳戶後，會產生第一組容器的GTM程式碼：</p>

![](https://storage.googleapis.com/venraas-github/img/GTMprogram.png)

##### Step 0-1: [Install GTM Codes in WebSite](https://developers.google.com/tag-manager/quickstart):
  * Paste this code as high in the **&lt;head&gt;** of the page as possible:
```
    <!-- Google Tag Manager -->
    <script>(function(w,d,s,l,i){w[l]=w[l]||[];
    w[l].push({'gtm.start': new Date().getTime(),event:'gtm.js'});
    var f=d.getElementsByTagName(s)[0],j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';
    j.async=true;j.src='https://www.googletagmanager.com/gtm.js
    ?id='+i+dl;f.parentNode.insertBefore(j,f);
    })(window,document,'script','dataLayer','GTM-XXXXXXX');
    </script>
    <!-- End Google Tag Manager -->
```
> `GTM-XXXXXXX` 需置換為您上個步驟所產生的 [GTM Container ID](#whats-gtm-container-id)

  * Additionally, paste this code immediately after the opening **&lt;body&gt;** tag:
```
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->
```
> `GTM-XXXXXXX` 需置換為您上個步驟所產生的 [GTM Container ID](#whats-gtm-container-id)

For more information about installing the Google Tag Manager snippet, visit our [Quick Start Guide](https://developers.google.com/tag-manager/quickstart)

#### Step 1: Create/Import Container

* Objective：匯入已經準備好的 VenRaasPageTag 程式碼
    * 請下載檔案 https://venraas.github.io/venraaspt/GTM-K4T7HCQ_workspace230.json 並另存新檔。
    * 在匯入 Container 的時候需要決定匯入時候選項是「覆蓋」或是「合併」，建議可以利用自動合併作法保留 Container 既有的內容。
    * 合併成果後基本範本程式就會匯入到 Container
    * 相關物件命名都會以 ven_ 為開頭名稱，有利於日後維護管理
###### VenRaaSPageTag gtm代碼匯入:
![](https://storage.googleapis.com/venraas-github/img/containerfile.png)
![](https://storage.googleapis.com/venraas-github/img/containermerge.png)
   </p>    上圖，可以預覽合併作業對於個別物件(Variable, Tags, Trigger, …) 的 新增，修改項目。</p>

#### Step 2: Customize js codes
* Objective：客製化以GTM開發指南為依歸，設計一個標準框架，可以透過簡單調整相容與各家網站程式架構中，分為共用的部分在GTM上、和各頁面客製化的部分程式碼。
![](https://storage.googleapis.com/venraas-github/img/sequencediagram.png)

##### Step 2-1: 調整 GTM Tags 程式碼取得主要變數（例如：uid, category…）</p>
###### 使用者至GTM console中，自行修改 GTM Tags: ven_init  Tag之函數（請參考function程式註解）:
  ![](https://storage.googleapis.com/venraas-github/img/tags.png)
```
//電商開發需要自行修改之函數
  //venraas device
  function ven_device() {
    //讀取使用者瀏覽網頁的裝置(如:pc, mb,...)
    var locationUrl = window.location.toLocaleString();
    var _device = "pc";
    if (locationUrl.indexOf('https://m.') != -1) {
      _device = "mb";
    }

    dataLayer.push({
      "ven_weblog.device": _device
    });
  }

  //venraas get user id if user had login
  function ven_uid() {
    //如果使用者已經登入,讀取user id(uid)
    //此範例為uid在url中帶入
    //uid=xxxxxx
    /*
    var url = new URL(location.href);
    if (getUrlParameter("uid") != '') {
      dataLayer.push({
        "ven_weblog.uid": url.searchParams.get("uid")
      });
    }
    */
    dataLayer.push({
      "ven_weblog.uid": "venraaspt.gtm"
    });
  }

  //venraas keyword if web page is search page or good page
  function ven_keyword() {
    //搜尋頁:傳入搜尋keyword；商品頁:若前一頁是從搜尋結果點過來的，傳入搜尋keyword
    //此範例為keyword在url中帶入
    //search=xxxxxx
    var value = getUrlParameter("search");
    if (value != '') {
      dataLayer.push({
        "ven_weblog.keyword": value
      });
    }
  }

  //venraas categ_code if web page is category page
  function ven_categ_code() {
    //當在分類頁面時,抓取分類代碼
    //此範例為cid在url中帶入
    //cid=xxxxxx
    var value = getUrlParameter("cid");
    if (value != '') {
      dataLayer.push({
        "ven_weblog.categ_code": value
      });
    }
  }

  //venraas from_rec if web page is goods page
  function ven_from_rec() {
    //當在商品頁面時,抓取前頁推薦代碼
    //此範例為from_rec在url中帶入
    //from_rec=xxxxxxxxxx
    var value = getUrlParameter("from_rec");
    if (value != '') {
      dataLayer.push({
        "ven_weblog.from_rec": value
      });
    }
  }

  //venraas gid if web page is goods page
  function ven_gid() {
    //當在商品頁面時,抓取商品代碼
    //此範例為gid在url中帶入
    //pid=xxxxxxx
    var value = getUrlParameter("pid");
    if (value != '') {
      dataLayer.push({
        "ven_weblog.gid": value
      });
    }
  }

  //venraas trans_i for 購物車頁面,訂單/結帳頁面
  function ven_trans_i(trans_i) {
    dataLayer.push({
      "ven_weblog.trans_i": trans_i
    });
  }

  //venraas ref_info for 購物車頁面
  function ven_ref_info(ref_info) {
    dataLayer.push({
      "ven_recomd.ref_info": ref_info
    });
  }

  //venraas w_categ_info
  function ven_w_categ_info(w_categ_info) {
    dataLayer.push({
      "ven_recomd.w_categ_info": w_categ_info
    });
  }

  //venraas cartAdd for 商品頁面
  //將商品放入購物車時呼叫
  function ven_cartAdd(gid) {
    dataLayer.push({
      "ven_weblog.gid": gid,
      "event" : "venCartAdd"
    });
  }

 (function() {
    //ven_int(token, domain);
    //token : VenRaaS 提供的token
    //domain : 您的EC Site的主要domain
    ven_int("xxxxxxx", "sampleec.com.tw");
  })();
```
> [token](#whats-venraas-token-and-code_name) 需與 VenRaaS Console 上的設定相同

##### [參考] gtm代碼主要函數（一般情況不需要修改）
###### 網頁瀏覽紀錄(weblog)(定義於GTM console中)： 

```
  //頁面瀏覽紀錄
  function ven_portal() {
    //首頁
    ven_log("pageload", "p");
  }
  function ven_category() {
    //分類頁面
    ven_categ_code();
    ven_log("pageload", "cap");
  }
  function ven_good() {
    //商品頁面
    ven_keyword();
    ven_categ_code();
    ven_gid();
    ven_from_rec();
    ven_log("pageload", "gop");
  }
  function ven_edm() {
    //edm頁面
    ven_log("pageload", "edm");
  }
  function ven_search() {
    //搜尋頁面
    ven_keyword();
    ven_log("pageload", "sep");
  }
  function ven_cart(trans_i) {
    //購物車頁面
    ven_trans_i(trans_i);
    ven_log("cartload", "scp");
  }
  function ven_order(trans_i) {
    //結帳頁面
    ven_trans_i(trans_i);
    ven_log("checkout", "orp");
  }
  function ven_MyFavorite() {
    //我的最愛頁
    ven_log("pageload", "wlp");
  }
  function ven_log(action, page_type) {
    //自訂頁面
    dataLayer.push(
      {
            "ven_weblog.action": action,
            "ven_weblog.page_type": page_type,
        "event": "venWeblog"
      }
    );
  }

  //其他需要使用之函數
  function getUrlParameter(name) {
    name = name.replace(/[\[]/, '\\[').replace(/[\]]/, '\\]');
    var regex = new RegExp('[\\?&]' + name + '=([^&#]*)');
    var results = regex.exec(window.location.href);
    return results === null ? '' : decodeURIComponent(results[1].replace(/\+/g, ' '));
  }
```
###### 推薦功能(ven_recomd)和其他需要使用之函數 (定義於GTM console中)：
```

  //venraas recomd
  //recPos : p, cap, gop...
  //recType : AlsoView, ClickStream
  //rowItems : 推薦商品數量
  //recomdCallback : 呼叫推薦功能後, 所呼叫的function. 如：recomdCallback(jsonStr);
  function ven_recomd(recPos, recType, rowItems, recomdCallback) {
    //呼叫推薦
    dataLayer.push({
      "ven_recomd.rec_pos": recPos,
      "ven_recomd.rec_type": recType,
      "ven_recomd.topk": rowItems,
      "ven_recomd.callback": recomdCallback,
      "event" : "venRecomd"
    });
  }

  //venraas trans_i for 購物車頁面,訂單/結帳頁面
  function ven_trans_i(trans_i) {
    dataLayer.push({
      "ven_weblog.trans_i": trans_i
    });
  }

  //venraas ref_info for 購物車頁面
  function ven_ref_info(ref_info) {
    dataLayer.push({
      "ven_recomd.ref_info": ref_info
    });
  }

  //venraas w_categ_info
  function ven_w_categ_info(w_categ_info) {
    dataLayer.push({
      "ven_recomd.w_categ_info": w_categ_info
    });
  }

  //venraas cartAdd for 商品頁面
  //將商品放入購物車時呼叫
  function ven_cartAdd(gid) {
    dataLayer.push({
      "ven_weblog.gid": gid,
      "event" : "venCartAdd"
    });
  }
```

##### Step 2-2: 加入 js codes 在電商各相關網頁（例如：首頁、商品頁…）
請參考 [範例網站](https://venraas.github.io/demo/GTM/portal.html)，並參考不同頁面的 View Source:
  ![](https://storage.googleapis.com/venraas-github/img/SampleSiteGoods.png)

* 以下列舉標準購物網站各頁面對應呼叫 [weblog](#網頁瀏覽紀錄weblog定義於gtm-console中) 的函數範例，最後包含自定擴充頁面寫法：

頁面/事件 | js function | 範例頁URL
--- | --- | ---
首頁 | function ven_portal(){} | [首頁範例](https://venraas.github.io/demo/GTM/portal.html)
分類頁/館架頁 | function ven_category(){} | [分類頁範例](https://venraas.github.io/demo/GTM/category.html?cid=)
商品頁 | function ven_good(){} | [商品頁範例](https://venraas.github.io/demo/GTM/good.html?cid=&pid=QFBW18-A900AC5V7&img_url=https://c.ecimg.tw/items/QFBW18A900AC5V7/000002_1572489444.jpg)
搜尋頁       | function ven_search(){}     | [搜尋頁範例](https://venraas.github.io/demo/GTM/search.html?search=iPhone+XS+MAX+512G)                                                                                                                                                                        
購物車頁      | function ven_cart(){}       | [購物車頁範例](https://venraas.github.io/demo/GTM/cart.html) (呼叫ven_cart，將購物車商品傳入trans_i)
eDM頁      | function ven_edm(){}        | [eDM頁範例](https://venraas.github.io/demo/GTM/edm.html)
結帳完成頁     | function ven_order(){}      | [結帳完成頁範例](https://venraas.github.io/demo/GTM/checkout.html?amount=1&total=26900)
點擊「加入購物車」按鈕 | function ven_cartAdd(){}    | 當客人將商品加入購物車時，需要送出cartadd log，作法可參考 [商品頁範例](https://venraas.github.io/demo/GTM/good.html?cid=&pid=QFBW18-A900AC5V7&img_url=https://c.ecimg.tw/items/QFBW18A900AC5V7/000002_1572489444.jpg) 點擊「放入購物車」鈕的動作。<br> `ven_cartAdd(gid);  //呼叫ven_cartAdd，並將加入購物車的gid傳入`
自定擴充頁面/事件 | function ven_log(action, page_type) | ref. [definition of action](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-action) and [definition of page type](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging)#definition-of-page-type)

* 呼叫推薦函數 ([ven_recomd](#推薦功能ven_recomd和其他需要使用之函數-定義於gtm-console中)) 的rec_type, rec_pos參數值列表

推薦版位 | rec_type | rec_pos | 範例頁URL
--- | --- | --- | ---
首頁-猜你喜歡 | ClickStream | p | [首頁範例](https://venraas.github.io/demo/GTM/portal.html)
分類頁/館架頁-您可能會喜歡 | ClickStream | cap | [分類頁範例](https://venraas.github.io/demo/GTM/category.html?cid=)
商品頁-看此商品也看 | AlsoView | gop | [商品頁範例](https://venraas.github.io/demo/GTM/good.html?cid=&pid=QFBW18-A900AC5V7&img_url=https://c.ecimg.tw/items/QFBW18A900AC5V7/000002_1572489444.jpg)
商品頁-依您的歷程推薦 | ClickStream | gop_cs | [商品頁範例](https://venraas.github.io/demo/GTM/good.html?cid=&pid=QFBW18-A900AC5V7&img_url=https://c.ecimg.tw/items/QFBW18A900AC5V7/000002_1572489444.jpg)<br>調整參數 `ven_recomd("gop_cs", "ClickStream", 10, recomd_callback);`

* View Source: <script>中新增一個function venraasJob
```

<script>
    function venraasJob() {
        ven_portal();//首頁瀏覽紀錄
        ven_recomd("p", "ClickStream", 10, recomd_callback);  //呼叫推薦功能: 參數1: rec_pos, 參數2: rec_type, 參數3: topk
    }
    
    function recomd_callback(jsonStr) {
        console.log("recomd callback data: " + jsonStr);
        //處理recomd傳回資料, 並顯示在網頁上.
        rowItems = 10;
        showItems = 5;
        scrollItems = 5;
        loop = true;
        recomdCallback(jsonStr);
    }
</script>
```
gtm內設置的代碼(ven_init)會在載入venraaspt.min.js後會去確認是否有venraasJob這個function，有就會去執行venraasJob。

#### Step 3: Publish & Testing
* Objective：發布 GTM 程式，建議發布前可以 Preview 並且測試成功後再發布上線。

### Terminology
#### [What’s GTM Container ID?](https://www.analyticsmania.com/post/google-tag-manager-id/)
  * Once you choose Container, you’ll see that very same GTM ID in the top right corner of the user interface.
![](https://storage.googleapis.com/venraas-github/img/GTM_ContainerID1.png)

  * The ID can also be found in the Admin section of the container.
![](https://storage.googleapis.com/venraas-github/img/GTM_ContainerID2.jpeg)

  * Or in the list of all accounts and containers.
![](https://storage.googleapis.com/venraas-github/img/GTM_ContainerID3.png)

#### What's VenRaaS Token and Code_Name?
  * 請至 [VenRaaS Console](http://console.venraas.tw/raas/) 的「公司管理」中，查看 Token 及 Code_Name，每一個EC Site (公司) 於系統建立時會設定一個唯一的 Token 與 Code_Name。
![](https://storage.googleapis.com/venraas-github/img/venraas%20token%20and%20codename.PNG)