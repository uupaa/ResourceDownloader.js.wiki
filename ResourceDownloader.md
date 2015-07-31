## API

- [new ResourceDownloader](#new-resourcedownloader)
    - [source](#resourcedownloaderprototypesource)
    - [remain](#resourcedownloaderprototyperemain)
    - [ontick](#resourcedownloaderprototypeontick)
    - [onerror](#resourcedownloaderprototypeonerror)


## new ResourceDownloader

new ResourceDownloader():ResourceDownloader は、インスタンスを生成します。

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

## ResourceDownloader.prototype.source

ResourceDownloader#source に URLString または URLStringArray を与えるとダウンロードを開始します。

- ダウンロードが完了したリソースは、ResourceDownloader#source[url] からアクセスできます
- ダウンロードしたデータは ArrayBuffer として格納されています
- ダウンロードが進展すると、ontick に指定した関数がコールバックされます
- ダウンロードが失敗すると、onerror に指定した関数がコールバックされます

```js
var url = "../lib/ResourceDownloader.js";
var dl = new ResourceDownloader();

dl.ontick = function() {
    dl[url].byteLength;
};
dl.source = url;
```

## ResourceDownloader.prototype.remain

ResourceDownloader#remain からダウンロード待ちのリソース数が取得できます。

## ResourceDownloader.prototype.ontick

ResourceDownloader#ontick には、ダウンロードする都度呼び出される関数を指定します。

## ResourceDownloader.prototype.onerror

ResourceDownloader#onerror には、ダウンロードに失敗した場合に呼び出される関数を指定します。





