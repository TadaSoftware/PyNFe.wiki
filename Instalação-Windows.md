Guia para instalar o PyNFe e suas dependências no Windows

### Windows

**xmlsec1**

Baixar todos os arquivos binários x86 ou x64 dependendo da arquitetura do Windows, extraí-los na mesma pasta, e colocar a pasta no path do Windows. Outra opção é compilar o xmlsec1 com arquivos de código fonte do site oficial.

Binários: ftp://ftp.zlatkovic.com/libxml/64bit/

Código fonte: https://www.aleksey.com/xmlsec/
              
Github: https://github.com/lsh123/xmlsec

**lxml**

Instale o lxml baixando no site o arquivo .whl (Não instalar com fontes do pip).
Baixar a mesma arquitetura do python (x86 ou x64)
http://www.lfd.uci.edu/~gohlke/pythonlibs/#lxml

Após baixar o arquivo, instale o arquivo usando o pip.
Ex:
```sh
pip install lxml‑3.7.0‑cp35‑cp35m‑win_amd64.whl
```

**pyopenssl e requests**

Digite na linha de comando/terminal:
```sh
pip install pyopenssl requests
```

**suds-jurko e pyxb** (Para NFS-e)
```sh
pip install suds-jurko pyxb
```

**PyNFe**
```sh
pip install https://github.com/TadaSoftware/PyNFe/archive/master.zip
```
NOTA: é necessário possuir permissão de administrador no console.

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)