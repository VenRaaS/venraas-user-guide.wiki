### TOC
* [Overview](#overview)
* [Installation](#installation)
* [Usage](#usage)
* [Examples](#examples)

### Overview
The recommendations are able to be invoked by the Javascript lib of [venraaspt.js](https://libs.venraas.tw/js/current/venraaspt.min.js).  
[venraaspt.js](https://libs.venraas.tw/js/current/venraaspt.min.js) is also applied in [User behavioral tracking](../wiki/User-behavioral-tracking-(Page-tagging)).  
Front-end script is able to get recommendation result easily through `venraastool.recomd` function with JSON input parameters.

![](https://drive.google.com/uc?id=0B78KhWqVkVmtYWxaN0NMQzAyOGc)

### Installation
Includes [venraaspt.js](https://libs.venraas.tw/js/current/venraaspt.min.js) lib in the page.
```
<script src="https://libs.venraas.tw/js/current/venraaspt.min.js"></script>
```

### Usage 
There're 2 parameters with `recomd` function:  
1. `paramJson` stands for [recommendation parameters](https://github.com/VenRaaS/venraas-user-guide/wiki/Recommendation-Request-(Rec-API)#parameters-definition) with JSON form.  
2. `cbf` stands for a customer callback function in where we usually parse the result and render to an UI component.

```
venraastool.recomd(recParam, cbf);
```

### Examples
* [demo page](http://venraas.github.io/venraaspt/recomd.html)

The following examples invoke recommendation and show the JSON result in alert box.  
Please embed following script into a webpage and surround with `<script>...</script>` tags.

#### Portal page - rec_type="ClickStream", rec_pos="p"
```
var recParam = {};
recParam.token = ${token};
recParam.rec_type = 'ClickStream';
recParam.rec_pos = 'p';
recParam.topk = 10;
recParam.device = 'pc';
recParam.uid = ${client id};

var cbf = function(jsonStr) {
	var pretty = JSON.stringify(JSON.parse(jsonStr), null, 2);
	alert(pretty);
}

venraastool.recomd(recParam, cbf);
```

#### Goods page - rec_type="AlsoView", rec_pos="gop"
```
var recParam = {};
recParam.token = ${token};
recParam.rec_type = 'AlsoView';
recParam.rec_pos = 'gop';
recParam.gid = '5509243';
recParam.categ_code= '310416';
recParam.w_categ_info = [ { 'code':'314114' }, { 'code':'312416' } ];
recParam.topk = 10;
recParam.device = 'pc';
recParam.uid = ${client id};

var cbf = function(jsonStr) {
	var pretty = JSON.stringify(JSON.parse(jsonStr), null, 2);
	alert(pretty);
}

venraastool.recomd(recParam, cbf);
```
