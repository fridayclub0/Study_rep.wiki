## クライアントサイド側(javascript)
```
function test_upload() {
	var formData = new FormData();
	var up_text = $('#ID').val();
	formData.append('up_txt',up_text);

	$.ajax({
       	url: '/upload_profile',
       	type: "POST",
       	contentType: false,
       	processData: false,
       	cache: false,
       	data: formData,
       	success: function(data){
       		console.log(data);
       	},
       	error: function(XMLHttpRequest,textStatus,errorThrown){
			alert('Error : ' + errorThrown+textStatus+XMLHttpRequest);
		}
   	});
}
``` 
---
## サーバーサイド側(ruby)
```
post 'test_upload' do
     upload_text = params['up_txt']

     res = 'response'
     res
end
```

