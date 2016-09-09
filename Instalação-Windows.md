Guia para instalar o PyNFe e suas dependências no Windows

### Windows

**xmlsec1**

Baixar todos os arquivos binários x86 ou x64 dependendo da arquitetura do Windows, extraí-los na mesma pasta, e colocar a pasta no path do Windows. Outra opção é compilar o xmlsec1 com arquivos de código fonte do site oficial.

Binários: ftp://ftp.zlatkovic.com/libxml/64bit/

Código fonte: https://www.aleksey.com/xmlsec/
              
              https://github.com/lsh123/xmlsec


**lxml, pyopenssl e requests**

Digite na linha de comando/terminal:
```sh
pip install lxml pyopenssl requests
```

**suds-jurko e pyxb** (Para NFS-e)
```sh
pip install suds-jurko pyxb
```

**PyNFe**
```sh
pip install https://github.com/leotada/PyNFe/archive/master.zip
```
NOTA: é necessário possuir permissão de administrador no console.

[Voltar](https://github.com/leotada/PyNFe/wiki)