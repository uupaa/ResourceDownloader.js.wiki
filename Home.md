ResourceDownloader.js はリソースを並列にダウンロードする機能を提供します。

dl.source に URL や URL の配列を与えると自動的にダウンロードを行います。  
進捗があると、ontick に指定した関数をコールバックします。ダウンロードが完了すると、dl.remain がゼロになります。  

ダウンロードしたリソースは ArrayBuffer の形で保持されています。ArrayBuffer へのアクセスは dl.source[url] で行います。


```js
    var dl = new ResourceDownloader();

    dl.ontick = function() {
        if (dl.remain === 0) {
            console.log("finished");
            // access to downloaded resource.
            dl["../lib/ResourceDownloader.js"].byteLength; // -> 1234
        }
    };
    dl.onerror = function(error) {
        console.error(error.message);
    };

    dl.source =  "../lib/ResourceDownloader.js";
    dl.source = ["../lib/WebModule.js",
                 "./index.html",
                 "./node.js",
                 "./nw.html",
                 "./package.json",
                 "./worker.js"];
```

## 非貪欲な並列ダウンロード

並列ダウンロードを行うとこのような Network グラフになります。  
並列ダウンロードは MaxConnection を枯渇させないように非貪欲に行います。  
より具体的には、同時に最大3〜4つ程のリソースを並列にダウンロードを行い、それらが全て終了するまで次のダウンロードを行いません。

![](http://gyazo.com/d67f80b27f1bbc423c3c8dad7e1e9615.png)