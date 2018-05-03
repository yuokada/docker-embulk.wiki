[What’s Digdag? — Digdag 0\.9\.5 documentation](http://docs.digdag.io/index.html)

- [satvidh/digdag\-embulk - Docker Hub](https://hub.docker.com/r/satvidh/digdag-embulk/)

    - [aaua/hello\-digdag](https://github.com/aaua/hello-digdag)

- [digdag/examples at 18d0e1bbfeff23083948dffcec4861fd132ad03c · treasure\-data/digdag](https://github.com/treasure-data/digdag/tree/18d0e1bbfeff23083948dffcec4861fd132ad03c/examples)

----

## Sample config.yml

```yaml
_export:
  docker:
    image: ubuntu:18.04

+repeat:
  for_each>:
    fruit: [apple, orange]
    verb: [eat, throw]
  _do:
    echo>: ${verb} ${fruit}
```

----

```yaml
+envecho:
  _export:
    foo: 445566
  
  +do:
    sh>: echo "${foo}"
```

```yaml
timezone: Asia/Tokyo

schedule:
  daily>: 09:00:00

_export:
  docker:
    image: ubuntu:18.04
    pull_always: true

+env_echo:
  _export:
    foo: 445566
  
  +do:
    sh>: echo "${foo}"
```
see: [Architecture — Digdag 0\.9\.5 documentation](http://docs.digdag.io/architecture.html?highlight=docker)