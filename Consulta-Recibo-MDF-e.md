Exemplo de como consultar o recibo de transmissão do MDF-e.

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

# Consulta Recibo do lote de envio
mdfe_recibo = mdfe.consulta_recibo('951200005950456')
print(mdfe_recibo.text)
```

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)