### TOC
* [Overview](#overview)

### Overview
The recommendations are able to be invoked by the Javascript lib of [venraaspt.js](https://libs.venraas.tw/js/v1.3/venraaspt.min.js).  
[venraaspt.js](https://libs.venraas.tw/js/v1.3/venraaspt.min.js) is also applied in [User behavioral tracking](../wiki/User-behavioral-tracking-(Page-tagging)).  
Front-end script is able to get recommendation result easily through `venraastool.recomd` function with JSON input parameters.
![](https://drive.google.com/uc?id=0B78KhWqVkVmtOHc0STJjR3g1Zk0)

### Installation
Includes [venraaspt.js](https://libs.venraas.tw/js/v1.3/venraaspt.min.js) lib in the page.
```
<script src="https://libs.venraas.tw/js/v1.3/venraaspt.min.js"></script>
```

### Usage 
There're 2 parameters with `recomd` function:  
1. `paramJson` stands for [recommendation parameters](https://github.com/VenRaaS/venraas-user-guide/wiki/Recommendation-Request-(Rec-API)#parameters-definition) with JSON form.  
2. `cbf` stands for a customer callback function in where we usually parse the result and render to an UI component.

```
venraastool.recomd(recParam, cbf);
```

### Example
* [demo page](http://venraas.github.io/venraaspt/rec.html)

#### Recommendation with portal page 
```
var recParam = {};
recParam.token = ${token};
recParam.page_type = 'p';
recParam.topk = 10;	

var cbf = function(){

}

```
