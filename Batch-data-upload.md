### TOC
* [Prerequisite](#prerequisite)
* [Installation](#installation)
 * [unpack package](#unpack-package)
 * [import public key](#import-public-key)
* [Upload data preparation](#upload-data-preparation)
* [Upload with single command](#upload-with-single-command)
* [Appendix](#appendix)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmteGpxU2FTRjFEYTQ)

### Prerequisite
* CentOS 6.6 or Ubuntu 14.04 with at least 3GB main memory
* bash shell
* gpg 2.0.14+
* java runtime 1.7+
* python 2.6+

### Installation
#### unpack package
`tar -xvf batch_data_up_down.tar`

the package folder struct should show as below:

<img src="https://drive.google.com/uc?id=0B78KhWqVkVmtR3RidGNfVFJLM00" width="400">

#### import public key
execute folloing instruction under the the path of `$CompanyName/batch_data_upload`

`gpg --import venkey.pub`

### Upload data preparation
#### File format description
* column delimiter: `TAB`
* file extension: .tsv
* file encoding: UTF-8
* fewline character: `LF` (0Ah - ASCII)
* column definition: check [data column definition](#data-column-definition) under Appendix session below

Filename | Description | Comments
--- | --- | ---
Goods.tsv | goods detail  |
Category.tsv | category structure |
GoodsCateCode.tsv | the mapping table of goods and its category |
OderList_${yyyyMMdd}.tsv | order information |
Customer.tsv | consumer information | optional

### Upload with single command
execute folloing instruction under the the path of `$CompanyName/batch_data_upload`

`source upload.sh`

---
### Appendix
#### Data column definition
##### Goods.tsv #####
Column name | Description
--- | ---
GID | 商品碼(考量到物品可能會上下架, 編碼要確認不可與過去重複)
GOODS_NAME | 商品名稱
GOODS_KEYWORD | 商品關鍵字串(關鍵字間用分號;分隔)
GOODS_BRAND | 商品品牌
GOODS_DESCRIBE | 商品描述
GOODS_SPEC | 商品規格
AVAILABILITY | [正整數值] 0, 1 or 2. (Explain: 0='out of stock';1='in stock';2='preorder')
CURRENCY | ISO 4217貨幣代碼, EX: TWD
SALE_PRICE | [數值] 價格
PROVIDER | 供應商ID
BARCODE_EAN13 | barcode EAN-13 ([https://en.wikipedia.org/wiki/International_Article_Number_(EAN) EAN - International Article Number])
BARCODE_UPC | barcode UPC ([https://en.wikipedia.org/wiki/Universal_Product_Code Universal Product Code])
FIRST_RTS_DATE | 首次上架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)

##### Category.tsv #####
Column name | Description
--- | ---
CATEGORY_NAME | 分類名稱
CATEGORY_CODE | 分類代碼
P_CATEGORY_CODE | 父類別代碼 (用以描述類別的父子關係)
LE | [正整數值] 1, 2, 3, 4.....此分類所屬階層，Explain：1=大/2=中/3=小/…細分類
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)

##### GoodsCateCode.tsv #####
Column name | Description
--- | ---
GID | 商品代碼
CATEGORY_CODE | 分類代碼
FUNC_TYPE | 自訂分類邏輯，例如：功能分類、品牌分類、行銷分類...etc
INSERT_DATE | 商品置入分類時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)
DISPLAY_START_DATE | 商品於分類上架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)
DISPLAY_END_DATE | 商品於分類下架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26)

