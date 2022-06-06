## Generate public/private to make login possible without password
More-info: https://www.ssh.com/academy/ssh/copy-id

### Generate key
```bash
ssh-keygen
```

### Copy to remote server
```bash
ssh-copy-id -i ~/.ssh/mykey.pub -p 22 user@host # private key is never copied
```

### test
```bash
ssh -i ~/.ssh/mykey -p 22 user@host
```

## scp - copy files
```bash
scp -P 22 <Username>@<IPorHost>:<PathToFile>   <LocalFileLocation>
```

## SSH tunnels
Link: https://medium.com/@apbetahouse45/how-to-run-jupyter-notebooks-on-remote-server-part-1-ssh-a2be0232c533
To start SSH tunneling on unix, open your terminal and enter the following command —

[Parameter explanation](https://explainshell.com/explain?cmd=ssh+-L+-N+-f+-l)
```bash
ssh -NL 1234:localhost:1234 username@172.26.36.128
ssh -NL 1234:localhost:1234 -i /path/to/private_key
```

fNT parametri avaa komennon taustalle
```bash
ssh -fNT -L 8888:localhost:8888 user@hostname
```