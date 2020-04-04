##### 1º
```bash
sudo eopkg add-repo Cantalupo https://solus.cantalupo.com.br/eopkg-index.xml.xz
```
##### 2º
```bash
sudo eopkg install nordvpn
```
##### 3º
```bash
sudo systemctl enable nordvpnd.service;sudo systemctl start nordvpnd.service
```
##### 4º
```bash
sudo nordvpn connect
```

![](https://i.imgur.com/YJY4xdP.png)