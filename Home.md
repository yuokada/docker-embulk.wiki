Welcome to the docker-embulk wiki!


----

## ENTRYPOINT or CMD

- [dockerのENTRYPOINTとCMDの書き方と使い分け、さらに併用 \- Qiita](https://qiita.com/hnakamur/items/afddaa3dbe48ad2b8b5c)
- [\[docker\] CMD とENTRYPOINT の違いを試してみた \- Qiita](https://qiita.com/hihihiroro/items/d7ceaadc9340a4dbeb8f#cmd-%E3%81%A8entrypoint-%E3%81%AE%E4%BD%B5%E7%94%A8%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

embulkとしてはシェルを介して実行しないとエラーになる。

```
% docker run --rm -it myembulk
standard_init_linux.go:190: exec user process caused "exec format error"
```