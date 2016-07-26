##BASE REQUEST URL API位置##
`[http_host]/admin/api/liananApi/`

##TWO METHOD 固定URL參數 ##
we have two method named get and insert 
<br>`[http_host]/admin/api/liananApi/get`
<br>`[http_host]/admin/api/liananApi/insert`

##OTHER PARAMETERS QUERY參數##
請參閱API REFERENCE 章節<br>
`[http_host]/admin/api/liananApi/get?req=list&handle=1`<br>
呼叫範例(jQuery)
`
var obj = {
    req : list,
    handle : 1,
};
var url = 'http://lianan-211.kitty-rock.com/admin/api/liananApi/get';
$.get(url,obj,function(res){
    // data handle.....
    console.log(res);
})
`
