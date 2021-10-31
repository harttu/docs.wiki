## Generate public/private to make login possible without password
More-info: https://www.ssh.com/academy/ssh/copy-id

### Generate key
```bash
ssh-keygen
```

### Copy to remote server
```bash
ssh-copy-id -i ~/.ssh/mykey -p 22 user@host
```

### test
```bash
ssh -i ~/.ssh/mykey -p 22 user@host
```

## scp - copy files
```bash
scp -P 22
```

