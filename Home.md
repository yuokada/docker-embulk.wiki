Welcome to the docker-embulk wiki!


----

## ENTRYPOINT or CMD

[dockerのENTRYPOINTとCMDの書き方と使い分け、さらに併用 \- Qiita](https://qiita.com/hnakamur/items/afddaa3dbe48ad2b8b5c)

embulkとしてはシェルを介して実行しないとエラーになる。

```
% docker run --rm -it myembulk
standard_init_linux.go:190: exec user process caused "exec format error"
```