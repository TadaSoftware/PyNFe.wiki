Exemplo de como consultar recibo, NF-e ou NFC-e.

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
envio = con.consulta_recibo(modelo='nfe', numero='12345') # nfe ou nfce
print (envio.text)
```