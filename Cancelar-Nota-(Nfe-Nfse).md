Exemplo de cancelamento de nota

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz
from pynfe.processamento.serializacao import SerializacaoXML
from pynfe.processamento.assinatura import AssinaturaA1
from pynfe.entidades.evento import EventoCancelarNota
from pynfe.entidades.fonte_dados import _fonte_dados
from pynfe.utils.flags import CODIGOS_ESTADOS
import datetime

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

cancelar = EventoCancelarNota(
	cnpj='99999999000199',                                # cnpj do emissor
	chave='99999999999999999999999999999999999999999999', # chave de acesso da nota
	data_emissao=datetime.datetime.now(),
	uf=uf,
	protocolo='123',                                      # número do protocolo da nota
	justificativa='Venda cancelada a pedido do cliente'
	)

# serialização
serializador = SerializacaoXML(_fonte_dados, homologacao=homologacao)
nfe_cancel = serializador._serializar_evento(cancelar)

# assinatura
a1 = AssinaturaA1(certificado, senha)
xml = a1.assinar(nfe_cancel)

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
envio = con.cancelar(modelo='nfce', evento=xml)               # modelo='nfce' ou 'nfe'

print (envio)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)