## Namespace

ResourceDownloader オブジェクトは、WebModule 名前空間以下に配置(`WebModule.ResourceDownloader`)されています。  

ResourceDownloader.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
ResourceDownloader オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

- [new ResourceDownloader](#new-resourcedownloader)
    - [source](#resourcedownloaderprototypesource)
    - [remain](#resourcedownloaderprototyperemain)
    - [ontick](#resourcedownloaderprototypeontick)
    - [onerror](#resourcedownloaderprototypeonerror)
    - [remove](#resourcedownloaderprototyperemove)
    - [clear](#resourcedownloaderprototypeclear)

## new ResourceDownloader

new ResourceDownloader(parallel:UINT8 = 3):ResourceDownloader は、インスタンスを生成します。

parallel は並列ダウンロード数の指定です。3 なら同時に最大3つまでのリソースをダウンロードします。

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

## ResourceDownloader.prototype.remove

ResourceDownloader#remove(url:URLString):void は、urlに一致するダウンロード済みのリソースを削除します、

## ResourceDownloader.prototype.clear

ResourceDownloader#clear には、ダウンロード済みの全てのリソースを削除します。
