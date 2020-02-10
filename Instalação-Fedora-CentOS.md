Guia para instalar o PyNFe e suas dependências no Fedora/CentOS

### Fedora 22/23
Para CentOS utilize o yum ao invés do dnf.

**pip para python 3**

digite na linha de comando/terminal:
```sh
sudo dnf install python3-pip
```
**xmlsec1 e openssl**
```sh
sudo dnf install xmlsec1 xmlsec1-openssl
```
**lxml, pyopenssl e requests**
```sh
sudo dnf install python3-lxml python3-pyopenssl python3-requests
```
**suds-jurko e pyxb** (Para NFS-e)
```sh
sudo pip3 install suds-jurko pyxb
```
**PyNFe**
```sh
sudo pip3 install https://github.com/TadaSoftware/PyNFe/archive/master.zip
```
NOTA: é necessário possuir senha do root.

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)