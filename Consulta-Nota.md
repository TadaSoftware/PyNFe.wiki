Exemplo de como consultar nota, NF-e ou NFC-e.

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
envio = con.consulta_nota('nfe', '99999999999999999999999999999999999999999999') # nfe ou nfce
print (envio.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)