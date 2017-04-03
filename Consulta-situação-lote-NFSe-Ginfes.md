Exemplo de como consultar situação lote Nfs-e padrão Ginfes v3.
```python
from pynfe.processamento.comunicacao import ComunicacaoNfse
from pynfe.processamento.serializacao import SerializacaoNfse
from pynfe.entidades.emitente import Emitente

# prestador
emitente = Emitente(
    cnpj='99999999000999',
    inscricao_municipal='1234'
    )

certificado = '/home/certificado.pfx'
senha = 'senha_do_certificado'
homologacao = True

serializador = SerializacaoNfse('ginfes')
xml = serializador.consultar_situacao_lote(emitente, '5')

con = ComunicacaoNfse(certificado, senha, 'ginfes', homologacao)
resposta = con.consultar_situacao_lote(xml)

print (resposta)
```