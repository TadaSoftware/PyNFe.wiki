Exemplo de como consultar o status do serviço MDF-e.

```python
from pynfe.processamento.mdfe import ComunicacaoMDFe
from pynfe.processamento.serializacao import SerializacaoXML
from pynfe.processamento.assinatura import AssinaturaA1
from pynfe.entidades.evento import (
    EventoCancelarNota,
    EventoEncerramento,
    EventoInclusaoCondutor,
    EventoInclusaoDFe,
    EventoInclusaoPagamento
)
from pynfe.entidades.fonte_dados import _fonte_dados
import datetime
from decimal import Decimal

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

# consulta status
mdfe_status = mdfe.status_servico()
print(mdfe_status.text)
```

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)