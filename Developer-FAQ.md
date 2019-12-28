## How to remove suffix of file names in bash

```
find . -name "*_iteblog.pdf" -exec sh -c 'mv "$1" "${1%_iteblog.pdf}.pdf"' _ {} \;
```