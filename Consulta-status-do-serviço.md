Exemplo de como consultar o status do serviço, NFe ou NFCe.

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
xml = con.status_servico('nfe')     # nfe ou nfce
print (xml.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)