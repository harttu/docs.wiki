# Some unix commands

## nc - open port 443
```bash
nc -nlvp 443
```

## jq - JSON
https://www.baeldung.com/linux/jq-command-json
```
cat json.txt | jq '.fruit'
```

## curl
```bash
curl -F ‘data=@path/to/local/file’ UPLOAD_ADDRESS
```

## tar
```
tar -czvf file.tar.gz directory
```

## watch
```bash
watch -n 1 -d free -m
```