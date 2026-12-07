Audit d'une solution

```
docker run --rm -v "${PWD}:/src:ro" aldanial/cloc /src --exclude-dir=bin,obj,packages,node_modules,.vs
```