## TOC
* [Overview](#overview)
* [Prerequisite](#prerequisite)
* [Installation](#installation)
  * [Unpack package](#unpack-package)
  * [Install gsutil](#install-gsutil)
  * [Setting Up Credentials](#setting-up-credentials)
  * [Set access domains](#set-access-domains)
* [Upload GOCC](#upload-gocc)
  * [Preparation of uploading data](#preparation-of-uploading-data)
    * [Files and format description](#files-and-format-description)
  * [Upload command](#upload-command) 
  * [Update command](#update-command) 
  * [ReTargeting command](#retargeting-command) 
* [Upload PV](#upload-pv)
* [Download weblog](#download-weblog-with-gsutil-tool)
* [Appendix](#appendix)
  * [Data column definition](#data-column-definition---google-docs)
    * [Goods.tsv](#goodstsv)
    * [Category.tsv](#categorytsv)
    * [GoodsCateCode.tsv](#goodscatecodetsv)
    * [Orderlist.tsv](#orderlisttsv)
    * [Customer.tsv](#customertsv-optional)

## Overview
![](https://storage.googleapis.com/venraas-github/img/raas_bdt.PNG)

The data storage component of VenRaaS hosts on [GCP - Google Cloud Platform](https://cloud.google.com/).  
On the server side, the cloud storage encrypts your data by [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) ([Google-Managed Encryption Keys](https://cloud.google.com/storage/docs/encryption/default-keys)).  
To protect your data as it travels over the Internet, the client slide tool - [gsutil](https://cloud.google.com/storage/docs/gsutil) [performs all operations (read and write) using transport-layer encryption](https://cloud.google.com/storage/docs/gsutil/addlhelp/SecurityandPrivacyConsiderations) [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security), commonly known as HTTPS.  
Please see [managing data encryption](https://cloud.google.com/storage/docs/encryption) for more detail.

## Prerequisite
* CentOS 7.x or Ubuntu 14.04
* Python 2.7

If you need upload gocc from Windows system, you could refer the following directions.
* [Using batch_data_transfer on Windows 10](https://paper.dropbox.com/doc/Windows-10batch_data_transfer-rEHDxWIvpCpm6pkHcRUAq) 

## Installation
#### Unpack package
`tar -xvf batch_data_transfer.tar`

the package folder structure shows as below:

<img src="https://storage.googleapis.com/venraas-github/img/batch_data_transfer_package.PNG" width="200"/>

#### Install [gsutil](https://cloud.google.com/storage/docs/gsutil)
Run `source install_gsutil.sh` at the command prompt.  
The package folder (gsutil) is placed under current user's home directory.

#### Setting Up Credentials
1. Run `gsutil config -e` at the command prompt  
 You receive the output as bellow:

```
This command will create a boto config file at /home/$username/.boto
containing your credentials, based on your responses to the following questions.
What is the full path to your private key file?
```
2. **Type the full path of the key file**,  
 e.g. `/home/$username/batch_data_transfer/venraas-aabbcc.json` and press Enter  
 You receive the following output:

```
Please navigate your browser to https://cloud.google.com/console#/project,
then find the project you will use, and copy the Project ID string from the
second column. Older projects do not have Project ID strings. For such projects,
 click the project and then copy the Project Number listed under that project.

What is your project-id?
```
3. Type "**venraas**" and press Enter.  
 You receive the following output:  

```
gsutil developers rely on user feedback to make improvements to the
tool. Would you like to send anonymous usage statistics to help
improve gsutil? [y/N]
```
4. Type "**n**" and press Enter.  
 You receive the following output and done:
```
Boto config file "/home/$username/.boto" created. If you need to use a
proxy to access the Internet please see the instructions in that file.
```

#### [Set access domains](https://cloud.google.com/storage/docs/troubleshooting#proxy-server)
```
accounts.google.com
*.googleapis.com
```
If you are accessing Cloud Storage through a proxy server or behind a firewall, you must allow access to above domains.

## Upload GOCC
### Preparation of uploading data 
#### Files and format description
There're 4 required and 1 optional table files to be prepared before you execute upload script.

Filename | Description | Required
--- | --- | ---
[Goods.tsv](#goodstsv) | goods detail  | v
[Category.tsv](#categorytsv) | category structure | v
[GoodsCateCode.tsv](#goodscatecodetsv) | the mapping table of goods and its category | v
[OrderList_${yyyyMMdd}.tsv](#orderlisttsv) | order information | v
[Customer.tsv](#customertsv) | consumer information |

* column definition: check [data column definition](#data-column-definition) under Appendix session below

All files should follows the format below:
* Include **header** in the first line
* column delimiter: `TAB`
* file extension: .tsv
* file encoding: UTF-8
* newline character: `LF` (0Ah - ASCII)

### Upload command
Run `./upload_gocc.sh` under unpacking directory.  
The script is also available with relative path execution, e.g. `~/batch_data_transfer/upload_gocc.sh`.

### Update command
Run `./update.sh` under the unpacking directory.  
You will see `batch update_data has uploaded completely` if data upload successfully.

The script packs `update_data/` and uploads to `gs://ven-cust-$CODENAME/gocc/update/`.  
System will update the ES cluster within 20 ~ 30 mins (usually, 2 ~ 3 mins if small data, 20 ~ 30 records).  
Kindly note that system accepts **update request once per 10 minutes**, the excessive requests will be discarded.

## ReTargeting Command
- Objective: interchange intermediate files to VenRaaS system via Google Storage 
- How To: Run the Shell command as below mapping table, the scripts will packs specific folder and uploads to gs dedicated Buckets.

|                 | Shell command                   | packs local directory                | Google Storage Path                                           |
| --------------- | ------------------------------- | ------------------------------------ | ------------------------------------------------------------- |
| upg             | `./retargeting_upg.sh upload`   | `retargeting/upg/input`              | `gs://ven-cust-$CODENAME/retargeting/upg/input/`              |
|                 | `./retargeting_upg.sh download` | `retargeting/upg/output`             | `gs://ven-cust-$CODENAME/retargeting/upg/output/`             |
| edm             | `./retargeting_edm.sh upload`   | `retargeting/edm/input`              | `gs://ven-cust-$CODENAME/retargeting/edm/input/`              |
|                 | `./retargeting_edm.sh download` | `retargeting/edm/output`             | `gs://ven-cust-$CODENAME/retargeting/edm/output/`             |
| user_clustering | `./retargeting_uc.sh upload`    | `retargeting/user_clustering/input`  | `gs://ven-cust-$CODENAME/retargeting/user_clustering/input/`  |
|                 | `./retargeting_uc.sh download`  | `retargeting/user_clustering/output` | `gs://ven-cust-$CODENAME/retargeting/user_clustering/output/` |

Kindly note that system accepts **retargeting request once per 10 minutes**, the excessive requests will be discarded.

## Upload PV 
Upload data for performance visualization console.  
* Upload data to cloud  
`gsutil cp $PV_FILENAME gs://ven-cust-$CODENAME/pv`
     
* List all weblog  
`gsutil ls gs://ven-cust-$CODENAME/pv`

## Download weblog with [gsutil Tool](https://cloud.google.com/storage/docs/quickstart-gsutil) 
where **$CODENAME** is specified in file **codename.txt** along with the given package.
* List all weblog  
`gsutil ls gs://ven-cust-$CODENAME/weblog/`

* Download weblog to local current folder  
`gsutil cp gs://ven-cust-$CODENAME/weblog/weblog_20160418*.tsv.gz .`

* Download weblog to local with the duration from Apr,18 to Apr,21  
`gsutil cp gs://ven-cust-$CODENAME/weblog/weblog_201604{18..21}*.tsv.gz .`

* Download weblog to local in parallel (perform a parallel copy with multi-threaded/multi-processing)  
`gsutil -m cp gs://ven-cust-$CODENAME/weblog/weblog_201604{18..21}*.tsv.gz .`


---
### Appendix
#### `'' (empty string)` stands for `null` value, please do not use string "null" for null cell.
#### All upload table should be composed of **one Header Line at the first row** of the file.

##### Goods.tsv
Column name | Description | Required
--- | --- | ---
GID | 商品碼 (GID永久唯一，不同商品GID不同) | v
PGID | 母商品的GID (若為多值，以逗號分隔) | 
GOODS_NAME | 商品名稱 | v
GOODS_KEYWORD | 商品關鍵字串(關鍵字間用逗號,分隔) | 
GOODS_BRAND | 商品品牌 | 
GOODS_DESCRIBE | 商品描述 | v
GOODS_SPEC | 商品規格 (Format : Json Object ,ex: {key1:val1, "尺寸":"M", "成分":"100%羊毛" ....}) | 
GOODS_IMG_URL | 商品圖片連結 | v
GOODS_PAGE_URL | 商品頁連結 | v
AVAILABILITY | [正整數值] 0, 1 or 2. (Explain: 0='out of stock';1='in stock';2='preorder') | v
CURRENCY | ISO 4217貨幣代碼, EX: TWD | v 
SALE_PRICE | [數值] 價格 | v
PROVIDER | 供應商ID | 
BARCODE_EAN13 | [EAN - International Article Number](https://en.wikipedia.org/wiki/International_Article_Number_(EAN))  | 
BARCODE_UPC | [Universal Product Code](https://en.wikipedia.org/wiki/Universal_Product_Code)
FIRST_RTS_DATE | 首次上架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | 
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v

##### Category.tsv
Column name | Description | Required
--- | --- | ---
CATEGORY_NAME | 分類名稱 | v
CATEGORY_CODE | 分類代碼 | v
P_CATEGORY_CODE | 父類別代碼 (用以描述類別的父子關係)，當最上層的類別時，請填入空字串 | v
LE | [正整數值] 1, 2, 3, 4.....CATEGORY_CODE分類代碼所屬階層，EX：1=大, 2=中, 3=小, …細分類 | 
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v

##### GoodsCateCode.tsv
Column name | Description | Required
--- | --- | ---
GID | 商品代碼 | v
CATEGORY_CODE | 分類代碼 | v
LE | CATEGORY_CODE所屬階層 | 
SORT | 分類順序| v
FUNC_TYPE | 自訂分類邏輯，例如：功能分類、品牌分類、行銷分類...etc |
INSERT_DATE | 商品置入分類時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v
DISPLAY_START_DATE | 商品於分類上架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) |
DISPLAY_END_DATE | 商品於分類下架時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) |
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v

##### Orderlist.tsv
Column name | Description | Required
--- | --- | ---
UID | 客編 | v
ORDER_NO | 訂單編號 | v
SEQ | [正整數值] 訂單中物品被給予的順序號, EX: 1, 2, 3, … | v
ORDER_DATE | 訂單日期時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v
GID | 商品碼 | v
SKU | SKU碼，區別顏色、尺寸..等 |
CURRENCY | ISO 4217貨幣代碼, EX: TWD | v
SALE_PRICE | [數值] 物品單價 | v
FINAL_PRICE | [數值] 最後結帳物品單價 | v
QTY | [數值] 數量 | v
FINAL_AMT | [數值] 小計 (AMOUNT) | v
PROMO_ID | 活動(促銷/行銷)代碼 |
AFFILIATE_ID | 導購代碼 | 
DC_PRICE | [數值] 折價金額 |
DELIVERY_TYPE | 配送方式 |
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v

##### Customer.tsv (optional)
Column name | Description | Required
--- | --- | --- 
UID | 客編 | v
GENDER | M, F 性別 (Explain: M=男 ;F=女) |
B_DATE | 出生年-月-日(時間格式yyyy-MM-dd) |
COUNTRY | ISO 3166-1 標準國家代碼, EX: TW |
AREA_1 | 居住地縣市區域1, ex. 新竹縣 |
AREA_2 | 居住地縣市區域2, ex. 竹東鎮 |
EDM_YN | Y, N 是否接收eDM (ex: Y=yes, N=no) | v [for eDM]
RETA_YN | Y,N 是否接收Retargeting (ex: Y=yes, N=no) | v [for Retargeting]
EMAIL | 電子郵件地址 | v [for eDM,Retargeting]
UPDATE_TIME | 更新時間(時間格式yyyy-MM-dd hh:mm:ss, EX: 2015-01-01 12:09:26) | v