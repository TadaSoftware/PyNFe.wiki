Exemplo de como consultar cadastro do contribuinte, NF-e ou NFC-e.

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
xml = con.consultar_cadastro('nfe','99999999999999')     # modelo = nfe ou nfce, cnpj(somente números)
print (xml.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)