##### 1º
```bash
sudo eopkg add-repo Cantalupo https://solus.cantalupo.com.br/eopkg-index.xml.xz
```
##### 2º
```bash
sudo eopkg install warsaw
```
##### 3º
```bash
sudo systemctl enable warsaw.service;sudo systemctl start warsaw.service
```
##### 4º
```bash
sudo /etc/init.d/warsaw start
```
##### 5º
```bash
reboot
```