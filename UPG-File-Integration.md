## TOC
* [Overview](#overview)
* [Input File Spec](#input-file-spec)
  * [user_prefer_goods](#user_prefer_goods)
  * [goods_promo](#goods_promo)
* [Feedback File Spec](#feedback-file-spec)
  * [recomduse_history](#recomduse_history)
* [Output File Spec](#output-file-spec)
  * [upg_i2recomdlist](#upg_i2recomdlist)

## Overview
- 目的：說明 ReTargeting 推薦的整合介面，
  - EC 可以透過 File 的方式上傳顧客的『願望清單』或是『未結帳購物車』，系統會依據客戶喜好分析產生『推薦的產品』清單，讓 EC 下載使用

![UPG files exchange](https://storage.googleapis.com/venraas-github/img/UPG_files_exchange.png)

# Input File Spec
## **user_prefer_goods**
- File Name: **user_prefer_goods.tsv** (Required)
  - All upload table are `**with title headline**`
  - Data column definition:

| **Column**  | **Description**                           | **Required** | **Sample**                       |
| ----------- | ----------------------------------------- | ------------ | -------------------------------- |
| add_date    | 使用者**加入清單**的日期／時間                         | V            | 2018-01-04 11:09:19              |
| w_list_type | List 類型，例如未結帳購物車(**cart**)、追蹤清單(**wish**) | V            | cart、wish 或是特定清單代碼               |
| uid         | User Id（客戶代號）                             | V            | 20080207011                      |
| categ_code  | Category Code of gid, 產品的類別代號             |              | (Option) 如果沒有Insert Empty String |
| gid         | Items/Goods ID, - 對於購物車，資料gid 可能會有多筆    | V            | 123456                           |
| update_time | data updated time                     | V            | 2018-02-07 00:59:46.000          |

## **goods_promo**
- 記錄目前正在促銷的清單，推薦清單將會參考促銷商品優先排序
- File Name: **goods_promo.tsv** (Optional)
  - All upload table are `**with title headline**`
  - Data column definition:

| **Column**  | **Description**               | **Required** | **Sample**              |
| ----------- | ----------------------------- | ------------ | ----------------------- |
| promo_id    | promotion 編號                  |              | 20180207                |
| promo_type  | promotion 類型，預留根據Type做不同的邏輯處理 |              | TopSales                |
| gid         | Item/Goods ID (商品編號)          | V            | 123456                  |
| start_date  | promotion 開始日期                |              | 2017-01-01              |
| end_date    | promotion 結束日期                |              | 2017-01-05              |
| update_time | data updated time         | V            | 2018-02-07 00:59:46.000 |

# Feedback File Spec
## **recomduse_history**
- 記錄實際發送清單
- File Name: **recomduse_history.tsv** (Optional)
  - All upload table are `**with title headline**`
  - Data column definition:

| **Column**  | **Description**               | **Required** | **Sample**              |
| ----------- | ----------------------------- | ------------ | ----------------------- |
| mail_date    | 發送日期                 |     V         | 20180207                |
| uid  | 發送uid |     V         | 1014001                |
| upg_id         | 此檔推薦的唯一編號 unique id            | V            | upg_123456                  |
| type  | List 類型，例如未結帳購物車(**cart**)、追蹤清單(**wish**)                |    V          | wish              |
| gid_list    | 推薦gid用,分隔                |              | 123456,112234,514222              |
| update_time | data updated time         | V            | 2018-02-07 00:59:46.000 |



# Output File Spec
- 系統收到 Input File 後隔天產生 Output File
## **upg_i2recomdlist**
- File Name: **upg_i2recomdlist.tsv**
- All upload table are `**with title headline**`
- Data column definition:

| **Column**  | **Description**                                                                    | **Sample**              |
| ----------- | ---------------------------------------------------------------------------------- | ----------------------- |
| rec_date    | 推薦計算日期                                                                             | 2017-04-11              |
| w_list_type | List 類型，例如未結帳購物車、追蹤清單                                                              | cart、wish 或是特定清單代碼      |
| uid         | User Id（客戶代號）                                                                      | 20080207011             |
| gid         | Item/Goods ID                                                                      | 123456                  |
| score       | 預測分數（0～1 值，越大越好）                                                                   | 0.98                    |
| alg_code    | 方法組合的邏輯，                                                                           | 1_AR_order_promote      |
| upg_id      | 此檔推薦的唯一編號 unique id                                                                |                         |
| group_key   | A/B Testing 使用的控制組觀察組識別頻道                                                          | ALL                     |
| hash_value    | - Base64 Encode (upg_ID,uid,group_key)，- 埋碼，eDM 產品 link url 的最後加上&edm_source= {$hash_value} |                         |
| update_time | data updated time                                                                                   | 2018-02-07 00:59:46.000 |




