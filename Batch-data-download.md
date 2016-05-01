### TOC
* [Install gsutil](#install-gsutil)
* [Setting Up Credentials](#setting-up-credentials)
* [Download weblog with gsutil](#download-weblog-with-using-the-gsutil-tool)

### Install [gsutil](https://cloud.google.com/storage/docs/gsutil)
#### Prerequisite
* Python 2.6.x or 2.7

#### Install
Run `source install.sh` at the command prompt  

### Setting Up Credentials
1. Run `gsutil config -e` at the command prompt  
You receive the output as bellow:

  ```
This command will create a boto config file at /home/test/.boto
containing your credentials, based on your responses to the following
questions.
What is the full path to your private key file?
```
2. **Type the full path of the key file**,  
e.g. `/home/test/batch_data_download/venraas-aabbcc.json` and press Enter  
You receive the following output:
  ```
Your private key file is readable by people other than yourself.
This is a security risk, since anyone with this information can use your service account.

Would you like gsutil to change the file permissions for you? (y/N)
```

3. Type "**Y**" and press Enter  
You receive the following output:  
  ```
The permissions on your file have been successfully modified.
The only access allowed is readability by the user (permissions 0400 in chmod).

Please navigate your browser to https://cloud.google.com/console#/project,
then find the project you will use, and copy the Project ID string from the
second column. Older projects do not have Project ID strings. For such projects,
 click the project and then copy the Project Number listed under that project.

What is your project-id?
```

4. Type "**venraas**" and press Enter  
You receive the following output and done:  
  ```
Boto config file "/home/test/.boto" created. If you need to use a
proxy to access the Internet please see the instructions in that file.
```

### Download weblog with [using the gsutil Tool](https://cloud.google.com/storage/docs/quickstart-gsutil) 
where **$CODENAME** is specified in file **codename.txt** along with the given package.
* List all weblog  
`gsutil ls gs://ven-cust-$CODENAME/weblog/`

* Download weblog to local current folder  
`gsutil cp gs://ven-cust-$CODENAME/weblog/weblog_20160418.tsv.gz .`

* Download weblog to local with the duration from Apr,18 to Apr,21  
`gsutil cp gs://ven-cust-$CODENAME/weblog/weblog_201604{18..21}.tsv.gz .`

* Download weblog to local in parallel model (perform a parallel copy)  
`gsutil -m cp gs://ven-cust-$CODENAME/weblog/weblog_201604{18..21}.tsv.gz .`
