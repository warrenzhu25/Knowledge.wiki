## How to remove suffix of file names in bash

```
find . -name "*_iteblog.pdf" -exec sh -c 'mv "$1" "${1%_iteblog.pdf}.pdf"' _ {} \;
```

## How to extract java strack trace from logs

```
grep -P "(WARN|ERROR|^\tat |Exception|^Caused by: |\t... \d+ more)"
```