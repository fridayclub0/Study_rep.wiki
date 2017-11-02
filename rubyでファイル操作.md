## 参考サイトは以下
[Rubyでファイルの書き込み・読み込みを行う方法](http://uxmilk.jp/22615)

## コーディング例

```
require 'json'


post '/submit_comment' do

  #js等から書き込むパラメータを受け取る

  uploadfile = params['file']
  imgpass = uploadfile(uploadfile) #画像をアップロードしている

  theme_sysid = params['sysid']
  comment = params['comment']
  commenter_sysid = params['author_sysid']
  hash = params['hash']
  t = Time.now
  date = t.strftime("%Y-%m-%d %H:%M:%S")


  #以下より本題のファイル操作

  File.open('./public/files/'+theme_sysid+'.txt','a') do |file|
    comments = {:date=>date,:commenter_sysid=>commenter_sysid,:comment=>comment,:imgpass=>imgpass,:hash=>hash}
    file.write(comments.to_json+"\n") #json形式で保存している
    file.close
  end

  File.open('./public/ver_files/'+theme_sysid+'_ver.txt','w+:utf-8') do |file|
      check_no = file.mtime
      file.write(file.mtime)
      file.close
   end

  return imgpass
end



#画像をファイルに保存する関数

def uploadfile(file)
  
  if file == 'none' 
    return 'no_image.png'
  end
  img = uniquestring_maker()
  pass = file[:tempfile]
  type = file[:type]
  pass = file[:tempfile].path
  
  if type == "image/gif"
    path = './public/img/'+img+'.gif'
    path2 = img+'.gif'
    FileUtils.cp(pass,path)
  elsif type == "image/png"
    path = './public/img/'+img+'.png'
    path2 = img + '.png'
    FileUtils.cp(pass,path)
  elsif type == "image/jpeg"
    path = './public/img/'+img+'.jpeg'
    path2 = img+'.jpeg'
    FileUtils.cp(pass,path)
  else
  end
  return path2
end
```