### TOC
* [Prerequisite](#prerequisite)
* [Installation](#installation)
 * [unpack package](#unpack-package)
 * [import public key](#import-public-key)
* [Upload with single command](#upload-with-single-command)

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

the package folder struct shows as below:

<img src="https://drive.google.com/uc?id=0B78KhWqVkVmtR3RidGNfVFJLM00" width="500">

#### import public key
execute folloing instruction under the the path of `$CompanyName/batch_data_upload`

`gpg --import venkey.pub`

### Upload with single command
execute folloing instruction under the the path of `$CompanyName/batch_data_upload`

`source upload.sh`

### User Behavior Logging - Page Tagging