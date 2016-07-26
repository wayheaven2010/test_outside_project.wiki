##BASE REQUEST URL API位置##
`[http_host]/admin/api/liananApi/`

##TWO METHOD 固定URL參數 ##
we have two method named get and insert 
<br>`[http_host]/admin/api/liananApi/get`
<br>`[http_host]/admin/api/liananApi/insert`

##OTHER PARAMETERS QUERY參數##
請參閱API REFERENCE 章節<br>


`[http_host]/admin/api/liananApi/get?req=list&handle=1` 
<br>
呼叫範例(jQuery)<br>
<br>
>var obj = {<br>
>&ensp;&ensp;&ensp;&ensp;req : list,<br>
>&ensp;&ensp;&ensp;&ensp;handle : 1,<br>
>};<br>
>var url = 'http://lianan-211.kitty-rock.com/admin/api/liananApi/get';<br>
>$.get(url,obj,function(res){<br>
>&ensp;&ensp;&ensp;&ensp;// data handle.....<br>
>&ensp;&ensp;&ensp;&ensp;console.log(res);<br>
>});<br>




##Security 安全性##
所有API請求，皆須先使用帳號密碼登入取得認證後。若為非法使用者 API的返回訊息為字串 : 

為了方便快速開發，我們先使用瀏覽器登入後台，在view中直接開發程式即可。