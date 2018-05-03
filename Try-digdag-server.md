[What’s Digdag? — Digdag 0\.9\.5 documentation](http://docs.digdag.io/index.html)

- [satvidh/digdag\-embulk - Docker Hub](https://hub.docker.com/r/satvidh/digdag-embulk/)

    - [aaua/hello\-digdag](https://github.com/aaua/hello-digdag)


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
