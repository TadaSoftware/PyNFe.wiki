Exemplo de código para Download de Nf-e por parte do destinatário na nota.

Informações: [NT2012/002](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=bUBJ/PmtKQo=)

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

uf = 'pr'
homologacao = True

certificado = "certificado.pfx"                           # certificado digital do destinatário da Nf-e.
senha = 'senha'
cnpj = '99999999000999'                                   # cnpj do destinatário da Nf-e.
chave = '9999999999999999999999999999999999999999999'     # chave da Nf-e contendo 44 caracteres.

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
# informar cnpj do destinatario e chave de acesso
xml = con.download(cnpj, chave)

print (xml.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)