- Objectives: 
  - Like mostly SaaS Service, EC Customer need provide complementary files to support data analytics.
  - The quality of predictive model is heavily dependent on the quality and quantity of data.
  - This document briefing the files location and format information
- Precondition 
  - the following files was designed own by customer and under specific privated folder
    - gs://venraas-cust-*{code_name}*/
![Batch Data Transfer](https://camo.githubusercontent.com/0fbd61aa9993dfb0a89351240930beca536caa91/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d304237384b685771566b566d7464486c4a53316c4b5430566e5a6b55)

# Files TOC
| Path                 | Archived File                                        | I/O    | Extracted Files                                                                                                                        | Description                  |
| -------------------- | ---------------------------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| ./gocc/              | {code_name}**_*****gocc_***{file_date}.tar.gz        | Input  | [Goods.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/Batch-data-transfer-(upload-and-download)#goodstsv)                     | 商品資訊檔                        |
|                      |                                                      |        | [Category.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/Batch-data-transfer-(upload-and-download)#categorytsv)               | 商品類別資訊檔                      |
|                      |                                                      |        | [GoodsCateCode.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/Batch-data-transfer-(upload-and-download)#goodscatecodetsv)     | 商品與類別關聯檔                     |
|                      |                                                      |        | [OrderList_${yyyyMMdd}.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/Batch-data-transfer-(upload-and-download)#orderlisttsv) | 訂單交易記錄檔                      |
|                      |                                                      |        | [Customer.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/Batch-data-transfer-(upload-and-download)#customertsv)               | 客戶基本資料檔                      |
| ./gocc/update        | {code_name}**_*****gocc_***{file_date}.tar.gz        | Input  |                                                                                                                                        | 動態更新產品資訊                     |
|                      |                                                      |        |                                                                                                                                        |                              |
| ./retargeting/input  | {code_name}**_*****retargeting_***{file_date}.tar.gz | Input  | [user_prefer_goods.tsv](http://user_prefer_goods.tsv)                                                                                  |                              |
|                      |                                                      |        | [goods_promo.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/ReTargeting-File-Integration#goods_promo)                         | 商品行銷資料檔                      |
| ./retargeting/output | {code_name}_upg_i2recomdlist_{file_date}.tar.gz      | Output | [upg_i2recomdlist.tsv](https://github.com/VenRaaS/venraas-user-guide/wiki/ReTargeting-File-Integration#upg_i2recomdlist)               | 記錄目前正在促銷的清單，推薦清單將會參考促銷商品優先排序 |
|                      |                                                      |        |                                                                                                                                        |                              |
| ./weblog             | weblog_{file_date}.tsv.gz                            | Output | weblog_{file_date}.tsv                                                                                                                 | 網頁瀏覽記錄檔                      |




