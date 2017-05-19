Exemplo de código para Download de Nf-e por parte do destinatário na nota.

Informações: [NT2012/002](http://www.nfe.fazenda.gov.br/portal/exibirArquivo.aspx?conteudo=bUBJ/PmtKQo=)
             
Manual_de_Orientacao_Contribuinte_v_6.00 Web Service – NfeDownloadNF

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

uf = 'pr'
homologacao = True

# certificado digital do destinatário da Nf-e.
certificado = "certificado.pfx"   
# senha do certificado digital                        
senha = 'senha'
# cnpj do destinatário da Nf-e.
cnpj = '99999999000999' 
# chave da Nf-e contendo 44 digitos.                                  
chave = '99999999999999999999999999999999999999999999'     

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
# informar cnpj do destinatario e chave de acesso
xml = con.download(cnpj, chave)

print (xml.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)