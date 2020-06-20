### TOC
* [Overview](#overview)
* [GTM setting steps](#gtm-setting-steps)
  * [Step 0: Create GTM Account](#step-0-create-gtm-account)
  * [Step 1: Create/Import Container](#step-1-createimport-container)
  * [Step 2: Customize js codes](#step-2-customize-js-codes)
* [Terminology](#terminology)

### Overview
* Objective </p>
    介紹主要流程和觀念透過 GTM 埋碼 RaaS Tracking Log 和 推薦 API，目的是可以依照文件的説明快速完成推薦API的整合測試。
* Audience: </p> 
    電商角度希望透過 GTM 安裝 VenRaaS PageTag，如果希望透過 javascript RESTful API 呼叫 VenRaaS 的話，請參考 [VenRaaS User-Guide:User behavioral tracking (Page tagging)](https://github.com/VenRaaS/venraas-user-guide/wiki/User-behavioral-tracking-(Page-tagging))。

![](https://storage.googleapis.com/venraas-github/img/raas_ubt.PNG)
### GTM setting steps
![](https://storage.googleapis.com/venraas-github/img/setupGTMforVenraasPageTag.png)
## Step 0: Create GTM Account

* Objective：建議一個 GTM 帳號，第一次建立 GTM Account 時會同時要求建立一個 Container ，並取得一個唯一的Container ID
    - 如果已經建立好 GTM 帳號的話，可以直接到 Step 1

* Step 0-0: gtm帳戶(account)和容器(container):
  * 使用者若是沒有 GTM帳戶，就需要建立帳戶和容器 (ref)
  * 新增帳戶(account)時，一定要新增一組容器(container)，一個帳號可以有多組容器.
![](https://storage.googleapis.com/venraas-github/img/createcontaineraccount.png)
   </p>  建立帳戶後，會產生第一組容器的GTM程式碼：
![](https://storage.googleapis.com/venraas-github/img/GTMprogram.png)
* Step 0-1: [Install GTM Codes in WebSite](https://developers.google.com/tag-manager/quickstart):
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
  * Additionally, paste this code immediately after the opening **&lt;body&gt;** tag:
```
    <!-- Google Tag Manager (noscript) -->
    <noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-XXXXXXX"
    height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
    <!-- End Google Tag Manager (noscript) -->
```
For more information about installing the Google Tag Manager snippet, visit our [Quick Start Guide](https://developers.google.com/tag-manager/quickstart)
## Step 1: Create/Import Container

* Objective：匯入已經準備好的 VenRaasPageTag 程式碼
    * 請下載檔案 https://venraas.github.io/venraaspt/GTM-K4T7HCQ_workspace230.json 並另存新檔。
    * 在匯入 Container 的時候需要決定匯入時候選項是「覆蓋」或是「合併」，建議可以利用自動合併作法保留 Container 既有的內容。
    * 合併成果後基本範本程式就會匯入到 Container
    * 相關物件命名都會以 ven_ 為開頭名稱
  ### VenRaaSPageTag gtm代碼匯入:
![](https://storage.googleapis.com/venraas-github/img/containerfile.png)
![](https://storage.googleapis.com/venraas-github/img/containermerge.png)
   </p>    上圖，可以預覽合併作業對於個別物件(Variable, Tags, Trigger, …) 的 新增，修改項目。</p>

## Step 2: Customize js codes
* Objective：由於各家網站對於細部的作法不同，需要配合網站的設計來調整後續的程式碼。
![](https://storage.googleapis.com/venraas-github/img/sequencediagram.png)

* Step 2-1: 調整 GTM Tags 程式碼取得主要變數（例如：uid, category…）</p>
  使用者至GTM console中，自行修改 GTM Tags: ven_init  Tag之函數（請參考function程式註解）:
  ![](https://storage.googleapis.com/venraas-github/img/tags.png)
### Terminology