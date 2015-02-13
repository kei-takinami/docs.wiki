# URX

## 提供しているサービス


### Mobile App Index
 　・URXが提供しているAPIからインデックス(登録)されたディープリンクを含むアプリの情報を取得できる。  
  　APIを簡単に操作できるようにSDKも提供。  
　 　[検索可能なアプリ一覧](http://developers.urx.com/intro/mobile-app-index.html)  


 　 ・インデックスされるためには  
　　　　- 　アプリでディープリンクの設定行う(遷移先とURLのマッピング)  
　　　　- 　Webページのタグ設定(Google App Indexing tags, Twitter Tags, Facebook App Link tags,URX Standard tags)  
　　　　　　　のどれか設定されていればOK =>すでに設定されていればなにもしなくてOK  
　　　　- 　URXに申請  

### Mobile App Indexの使用例
 　　音楽検索アプリで、"Lady Gaga" を検索するとビデオ、写真、ライブチケット、記事などが表示され、  
 　　対象をクリックすると、それに対応するアプリ(Pinterest、Buzzfeed、Spotify、Youtube、etc..)に遷移。  
 　　アプリが存在しない場合はwebまたはインストール画面に。  
 　　https://itunes.apple.com/us/app/access-point/id930569541  


### APIの検索結果例
JSONで返却される
```html
{
"@context": "http://schema.org",
"@type": "http://schema.org/VideoObject",
"description": "Music video by Lady Gaga performing Poker Face. YouTube view counts pre-VEVO: 26,232,487. (C) 2008 Interscope Records",
"duration": "PT3M36S",
"image": "http://i.ytimg.com/vi/bESGLojNYSo/maxresdefault.jpg",
"name": "Lady Gaga - Poker Face",
"potentialAction": {
    "@type": "WatchAction",
    "description": "Watch Video",
    "image": "http://s.ytimg.com/yts/img/favicon-vfldLzJxy.ico",
    "name": "YouTube",
    "target": {
        "@type": "EntryPoint",
        "urlTemplate": "https://urx.io/http://www.youtube.com/watch?v=bESGLojNYSo"
    }
        }
}
```

### APIの検索からディープリンクへの一連の流れ




