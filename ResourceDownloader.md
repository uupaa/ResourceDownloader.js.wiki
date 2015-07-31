## API

```
ResourceDownloader["prototype"] = Object.create(ResourceDownloader, {
    "constructor": { "value": ResourceDownloader }, // new ResourceDownloader():ResourceDownloader
    "source": {
        "set": setSource,                                        // this.source = URLString|URLStringArray
        "get": function()   { return this._source;          } }, // this.source:Object
    "remain": {
        "get": function()   { return this._remain.length;   } },
    "ontick": {
        "set": function(fn) { this._ontick = fn;            },   // this.ontick = function():void
        "get": function()   { return this._ontick;          } }, // this.ontick:Function
    "onerror": {
        "set": function(fn) { this._onerror = fn;           },   // this.onerror = function(error:Error):void
        "get": function()   { return this._onerror;         } }, // this.onerror:Function
});
```