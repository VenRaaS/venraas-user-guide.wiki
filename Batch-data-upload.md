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