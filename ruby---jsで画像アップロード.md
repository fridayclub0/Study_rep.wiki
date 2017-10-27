## Javascript
```
...

var formData = new FormData();
	
formData.append('file','none');
if ($("input[name='input_themeimg']").val()!== '') {
    files = $("input[name='input_themeimg']").prop("files");
    formData.append('file',files[0]);
}

$.ajax({
   url: 'submit',
   type: "POST",
   contentType: false,
   processData: false,
   cache: false,
   data: formData,
   success: function(){},
   error: function(XMLHttpRequest,textStatus,errorThrown){alert('Error : ' + errorThrown);}
});
```
## ruby
```
require 'fileutils'

post '/submit' do
  uniq_str = uniquestring() #ユニークな文字列を返す関数(これは自分で作る)
  file = params[:file]
  pass = file[:tempfile]
  type = file[:type]
  pass = file[:tempfile].path
  
  if type == "image/gif"
    path = './public/img/'+uniq_str+'.gif'
    path2 = uniq_str +'.gif'
    FileUtils.cp(pass,path)
  elsif type == "image/png"
    path = './public/img/'+uniq_str+'.png'
    path2 = uniq_str + '.png'
    FileUtils.cp(pass,path)
  elsif type == "image/jpeg"
    path = './public/img/'+uniq_str+'.jpeg'
    path2 = uniq_str+'.jpeg'
    FileUtils.cp(pass,path)
  else
  end
  path2
end
```
