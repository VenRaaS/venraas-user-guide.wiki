## TOC
* [Overview](#overview)
* [Input File Spec](#input-file-spec)
  * [group_sort](#group_sort)
  * [group2category](#group2category)
  * [class_feat](#class_feat)

## Overview
- 目的：說明 ReTargeting 推薦的整合介面，
  - EC 可以透過 File 的方式上傳樓層排序、樓層對應類別、樓層業績，系統會依據使用者偏好及樓層設定或業績來調整樓層顯示順序
![](https://d2mxuefqeaa7sj.cloudfront.net/s_F35033C4C8919E5A99E30D9084AB04D75E3BEF7560CD24F551679AC74504A4C6_1517974199213_image.png)

# Input File Spec
## **group_sort**
- File Name: **group_sort.tsv**
- All upload table are `**with title headline**`
- Data column definition:

| **Column**  | **Description**                           | **Required** | **Sample**                       |
| ----------- | ----------------------------------------- | ------------ | -------------------------------- |
| group_id    | 樓層ID                         | V            | 0201001              |
| group_name | 樓層名稱 |             | 家用一課               |
| sort         | 樓層順序                             | V            | 99                      |
| update_time | data updated time                     | V            | 2019-10-30 00:59:46.000          |

## **group2category**
- 記錄樓層與類別的對應關係
- File Name: **group2category.tsv**
  - All upload table are `**with title headline**`
  - Data column definition:

| **Column**  | **Description**               | **Required** | **Sample**              |
| ----------- | ----------------------------- | ------------ | ----------------------- |
| group_id    | 樓層ID                  |    V          | 0201001                |
| category_code  | 類別ID |   V           | 1706900000                |
| update_time | data updated time         | V            | 2019-10-30 00:59:46.000 |

## **class_feat**
- 記錄每日樓層業績資料
- File Name: **class_feat.tsv**
  - All upload table are `**with title headline**`
  - Data column definition:

| **Column**  | **Description**               | **Required** | **Sample**              |
| ----------- | ----------------------------- | ------------ | ----------------------- |
| sale_date    | 銷售日期                 |     V         | 2019-10-30                |
| group_id  | 樓層ID |     V         | 0201001                |
| sale_qty         | 銷售數量            | V            | 7519                  |
| sale_amt  | 銷售金額                |    V          | 6118408              |
| update_time | data updated time         | V            | 2019-10-30 00:59:46.000 |







