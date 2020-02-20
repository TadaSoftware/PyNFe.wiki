Exemplo de carta de correção

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz
from pynfe.processamento.serializacao import SerializacaoXML
from pynfe.processamento.assinatura import AssinaturaA1
from pynfe.entidades.evento import EventoCartaCorrecao
from pynfe.entidades.fonte_dados import _fonte_dados
import datetime

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

carta_correcao = EventoCartaCorrecao(
	cnpj='99999999000199',                                # cpf ou cnpj do emissor
	chave='99999999999999999999999999999999999999999999', # chave de acesso da nota
	data_emissao=datetime.datetime.now(),
	uf=uf,
	n_seq_evento=1,                                       #  
        correcao='Correção a ser considerada, texto livre. A correção mais recente substitui as anteriores.'
	)

# serialização
serializador = SerializacaoXML(_fonte_dados, homologacao=homologacao)
nfe_cc = serializador.serializar_evento(carta_correcao)

# assinatura
a1 = AssinaturaA1(certificado, senha)
xml = a1.assinar(nfe_cc)

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
envio = con.evento(modelo='nfe', evento=xml)               # modelo='nfce' ou 'nfe'

print(envio.text)
```

[Voltar](https://github.com/leotada/PyNFe/wiki)