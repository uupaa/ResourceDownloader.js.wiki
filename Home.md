ResourceDownloader.js はリソースを並列にダウンロードする機能を提供します。

dl.source に URL や URL の配列を与えると自動的にダウンロードを行います。  
進捗があると、ontick に指定した関数をコールバックします。ダウンロードが完了すると、dl.remain がゼロになります。


```js
    var dl = new ResourceDownloader();

    dl.ontick = function() {
        if (dl.remain === 0) {
            console.log("finished");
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
