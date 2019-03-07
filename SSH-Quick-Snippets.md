# SSH

## Copy file back to local

- Regular SSH
```sh
ssh user@hostname 'cat /tmp/remotefile.conf' > /tmp/localfile.conf
```
Reference: https://unix.stackexchange.com/a/177837/164172 


- CF SSH
```sh
cf ssh <appname> -c 'cat /tmp/remotefile.conf' > /tmp/localfile.conf
```