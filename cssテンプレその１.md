## クリアフィックス
```
#selecter:after {
     content : "";
     display : block;
     clear : both;
}
```
## 中央に配置
```
#selecter {
     position : absolute;

     width : 任意;
     height : 任意;

     top : 0;
     bottom : 0;
     left : 0;
     right : 0;
}
```    
## リストなどを横並び表示
```
ul li {
     float : left;
     width : auto;
}
ul:after { クリアフィックスの記述 }
```

## テキストの縦方向の中央表示
```
line-height:"親要素の高さ"
```
[行の高さを指定する](http://www.htmq.com/style/line-height.shtml)