### TOC
* [Overview](#overview)
* [Request format](#request-format)
  * [POST with Json form](#examples---post-with-json-form)
    * [Basic](#basic)
      * [Portal page](#portal-page---rec_typeclickstream-rec_posp)
      * [Category page](#category-page---rec_typeclickstream-rec_poscap)
      * [Goods page](#goods-page---rec_typealsoview-rec_posgop)
    * [Advance](#advanced)
      * [Category page (Leaf)](#category-page-leaf---rec_typeclickstream-rec_poscap_leaf)
      * [Goods page (Click Stream)](#goods-page-click-stream---rec_typeclickstream-rec_posgop_cs)
      * [Search page](#search-page---rec_typeclickstream-rec_possep)
      * [Order page](#order-page---rec_typeclickstream-rec_posorp)
  * [GET with URI parameters](#examples----get-with-uri-parameters)  
  * [Parameters definition](#parameters-definition)

### Overview
![](https://drive.google.com/uc?id=0B78KhWqVkVmtVXlWT1JJamtteFE)

### Request format
We recommend POST with Json form (parameters) for production recommendation requests and URI with GET method for testing. 

#### Examples - POST with Json form
* `content-type:application/x-www-form-urlencoded` should be described in [http header](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields).