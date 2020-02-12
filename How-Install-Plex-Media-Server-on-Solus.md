##### 1º
```bash
sudo eopkg add-repo Cantalupo https://solus.cantalupo.com.br/eopkg-index.xml.xz
```
##### 2º
```bash
sudo eopkg install plexmediaserver
```
##### 3º
```bash
sudo systemctl enable plexmediaserver.service;sudo systemctl start plexmediaserver.service
```
##### 4º
[http://localhost:32400/web/index.html](http://localhost:32400/web/index.html)