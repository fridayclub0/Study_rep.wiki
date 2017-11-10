## ランダムな文字列を返す関数を考察する
モード選択
- A: 全角英字
- a: 半角英字
- d: 数字
- j: 日本語

```
//ランダム文字列精製関数

function gen_ran(mode,len){
	var charset = '';
	if ( mode.match('A') ){charset = charset + 'ABCDEFGHIJKLNMOPQRSTUVWXYZ';}
	if ( mode.match('a') ){charset = charset + 'abcdefghijklmnopqrstuvwxyz';}
	if ( mode.match('d') ){charset = charset + '0123456789';}
	if ( mode.match('j') ){charset = charset + 'あいうえおかきくけこさしすせそたちつてとなにぬねのはひふへほまみむめもやゆよらりるれろわおん';}

	var cs_len = charset.length;
	var ran = "";
	
	for(var i=0; i<len; i++){ran += charset[Math.floor(Math.random()*cs_len)];}
	return ran;
}



//ランダム文字列を要素にセットする為の関数

function sethash(mode,len){
	hash = gen_ran(mode,len);
	$('#testinput').val(hash);
}
```