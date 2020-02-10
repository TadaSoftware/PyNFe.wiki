Guia para instalar o PyNFe e suas dependências no Mac El Capitan

### Mac El Capitan

digite na linha de comando/terminal:
**xmlsec1 e openssl**
```sh
brew install openssl
brew install xmlsec1
brew install libxml2
brew install libxslt
brew link libxml2 --force
brew link libxslt --force
```
**lxml, pyopenssl e requests**
```sh
sudo pip3 install lxml pyopenssl requests
```
**suds-jurko e pyxb** (Para NFS-e)
```sh
sudo pip3 install suds-jurko pyxb
```
**PyNFe**
```sh
sudo pip3 install https://github.com/TadaSoftware/PyNFe/archive/master.zip
```

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)