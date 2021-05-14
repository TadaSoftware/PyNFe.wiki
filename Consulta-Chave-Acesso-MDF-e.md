Exemplo de como consultar o MDF-e pela chave de acesso

```python
from pynfe.processamento.mdfe import ComunicacaoMDFe

# configurações gerais
certificado = ""
senha = ""
uf = 'PR'
homologacao = True
CPFCNPJ = ""
chave = ""
protocolo = ""

# instancia da classe
mdfe = ComunicacaoMDFe(uf, certificado, senha, homologacao)

# Consulta MDFe pela chave de acesso
mdfe_consulta = mdfe.consulta(chave)
print(mdfe_consulta.text)
```

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)