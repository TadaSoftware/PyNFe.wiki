Exemplo de como consultar Nfs-e padrão Ginfes v3.
```python
from pynfe.processamento.comunicacao import ComunicacaoNfse
from pynfe.processamento.serializacao import SerializacaoNfse
from pynfe.processamento.assinatura import AssinaturaA1
from pynfe.entidades.emitente import Emitente

# prestador
emitente = Emitente(
    cnpj='99999999000999',
    inscricao_municipal='1234'
    )

certificado = '/home/certificado.pfx'
senha = 'senha_do_certificado'
homologacao = True
autorizador = 'ginfes'

serializador = SerializacaoNfse(autorizador)
nfse = serializador.consultar_nfse(emitente, 6)

a1 = AssinaturaA1(certificado, senha, autorizador)
xml = a1.assinarConsulta(nfse, retorna_string=True)

con = ComunicacaoNfse(certificado, senha, autorizador, homologacao)
resposta = con.consultar(xml)

print (resposta)
```