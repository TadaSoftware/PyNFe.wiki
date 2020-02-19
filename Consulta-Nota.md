Exemplo de como consultar nota, NF-e ou NFC-e.

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

chave_acesso = '99999999999999999999999999999999999999999999'
con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
envio = con.consulta_nota('nfe', chave_acesso) # nfe ou nfce
print (envio.text.encode('utf-8')) # SEFAZ SP utilizar envio.content
```

Retirar apenas o conteúdo da tag <protNFe> (para montar o <nfeProc>) após a consulta.

```python
from lxml import etree
from pynfe.utils.flags import NAMESPACE_NFE

ns = {'ns':NAMESPACE_NFE}
prot = etree.fromstring(envio.text.encode('utf-8')) # SEFAZ SP utilizar envio.content
status = prot[0][0].xpath('ns:retConsSitNFe/ns:cStat', namespaces=ns)[0].text
if status == '100':
  prot_nfe = prot[0][0].xpath('ns:retConsSitNFe/ns:protNFe', namespaces=ns)[0]
  xml = etree.tostring(prot_nfe, encoding='unicode')
  print(xml)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)