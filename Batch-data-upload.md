### TOC
* [Overview](#Overview)
* [Prerequisite](#prerequisite)
* [Installation](#installation)
 * [Unpack package](#unpack-package)
 * [Import public key](#import-public-key)
* [Preparation of uploading data](#preparation-of-uploading-data)
 * [Files and format description](#files-and-format-description)
* [Upload with single command](#upload-with-single-command)
* [Appendix](#appendix)
 * [Data column definition](#data-column-definition)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtVjJra3lZc2dyc1k)

### Prerequisite
* CentOS 6.6 or Ubuntu 14.04 with at least 3GB main memory
* bash shell
* gpg 2.0.14+
* java runtime 1.7+
* python 2.6+

### Installation
#### Unpack package
`tar -xvf batch_data_up_down.tar`

the package folder structure shows as below:

<img src="https://drive.google.com/uc?id=0B78KhWqVkVmtR3RidGNfVFJLM00" width="400">

#### Import public key
`gpg --import venkey.pub`

the instruction should be executed under the the path of `$CompanyName/batch_data_upload`

### Preparation of uploading data 
#### Files and format description
There're 4 required and 1 optional table files to be prepared before you execute upload script.

Filename | Description | Comments
--- | --- | ---
[Goods.tsv](#goodstsv) | goods detail  |
[Category.tsv](#categorytsv) | category structure |
[GoodsCateCode.tsv](#goodscatecodetsv) | the mapping table of goods and its category |
[OrderList_${yyyyMMdd}.tsv](#orderlisttsv) | order information |
[Customer.tsv](#customertsv) | consumer information | optional

* column definition: check [data column definition](#data-column-definition) under Appendix session below

All files should follows the format below:
* column delimiter: `TAB`
* file extension: .tsv
* file encoding: UTF-8
* fewline character: `LF` (0Ah - ASCII)

### Upload with single command
`source upload.sh`

the instruction should be executed under the the path of `$CompanyName/batch_data_upload`

---
### Appendix
#### Data column definition
##### Goods.tsv
Column name | Description
--- | ---
GID | 商品碼 (GID永久唯一，不同商品GID不同) | required
GOODS_NAME | 商品名稱 | required
GOODS_KEYWORD | 商品關鍵字串(關鍵字間用分號;分隔) | 
GOODS_BRAND | 商品品牌 | 
GOODS_DESCRIBE | 商品描述 | required
GOODS_SPEC | 商品規格 (Format : Json Object ,ex: {key1:val1, "尺寸":"M", "成分":"100%羊毛" ....}) |
AVAILABILITY | [正整數值] 0, 1 or 2. (Explain: 0='out of stock';1='in stock';2='preorder') | required
CURRENCY | ISO 4217貨幣代碼, EX: TWD | required
SALE_PRICE | [數值] 價格 | required
PROVIDER | 供應商ID |
BARCODE_EAN13 | barcode EAN-13 ([https://en.wikipedia.org/wiki/International_Article_Number_(EAN) EAN - International Article Number]) |
BARCODE_UPC | barcode UPC ([https://en.wikipedia.org/wiki/Universal_Product_Code Universal Product Code])
FIRST_RTS_DATE | 首次上架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) |
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | required

##### Category.tsv
Column name | Description | Comment
--- | --- | ---
CATEGORY_NAME | 分類名稱 | required
CATEGORY_CODE | 分類代碼 | required
P_CATEGORY_CODE | 父類別代碼 (用以描述類別的父子關係) | required
LE | [正整數值] 1, 2, 3, 4.....此分類所屬階層，Explain：1=大/2=中/3=小/…細分類 | required
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | required

##### GoodsCateCode.tsv
Column name | Description
--- | --- 
GID | 商品代碼 | required
CATEGORY_CODE | 分類代碼 | required
FUNC_TYPE | 自訂分類邏輯，例如：功能分類、品牌分類、行銷分類...etc |
INSERT_DATE | 商品置入分類時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) |
DISPLAY_START_DATE | 商品於分類上架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) |
DISPLAY_END_DATE | 商品於分類下架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) |
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | required

##### Orderlist.tsv
Column name | Description | 
--- | --- | 
UID | 客編 | required
ORDER_NO | 訂單編號 | required
SEQ | [正整數值] 訂單中物品被給予的順序號, EX: 1, 2, 3, … | required
ORDER_DATE | 訂單日期時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | required
GID | 商品碼 | required
CURRENCY | ISO 4217貨幣代碼, EX: TWD | required
SALE_PRICE | [數值] 物品單價 | required
FINAL_PRICE | [數值] 最後結帳物品單價 | required
QTY | [數值] 數量 | required
FINAL_AMT | [數值] 小計 (AMOUNT) |
PROMO_ID | 活動(促銷/行銷)代碼 |
DC_PRICE | [數值] 折價金額 |
DELIVERY_TYPE | 配送方式 |
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | required

##### Customer.tsv (optional)
Column name | Description
--- | ---
UID | 客編
GENDER | M, F 性別 (Explain: M=男 ;F=女)
B_DATE | 出生年-月-日(時間格式yyyy-MM-dd)
COUNTRY | ISO 3166-1 標準國家代碼, EX: TW
AREA_1 | 居住地縣市區域1, ex. 新竹縣
AREA_2 | 居住地縣市區域2, ex. 竹東鎮
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)