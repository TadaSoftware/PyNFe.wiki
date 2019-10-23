Exemplo de como consultar cadastro do contribuinte, NF-e ou NFC-e.

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
# Algumas UF's não possuem homologação para este serviço
homologacao = True

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
xml = con.consulta_cadastro('nfe','99999999999999')     # modelo = nfe ou nfce, cnpj(somente números)
print (xml.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)