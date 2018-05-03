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