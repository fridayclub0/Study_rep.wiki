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