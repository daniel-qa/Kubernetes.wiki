
## [kubectl-commands](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)

### * kubectl cp

拷貝檔案
要注意，pod預設路徑為 workdir, 只能拷貝檔案
```
kubectl cp  laravel-7c56d657f7-zg467:readme.md /opt/tmp/test.txt
kubectl cp  laravel-7c56d657f7-zg467:.env /opt/tmp/.env
```