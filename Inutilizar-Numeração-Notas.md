Exemplo de inutilização de faixa de numeração de Notas (NF-e e NFC-e)

```python
from pynfe.processamento.comunicacao import ComunicacaoSefaz

certificado = "/home/user/certificado.pfx"
senha = 'senha'
uf = 'pr'
homologacao = True

con = ComunicacaoSefaz(uf, certificado, senha, homologacao)
envio = con.inutilizacao(
    modelo='nfe',                                # nfe ou nfce
    cnpj='99999999000199',                       # cnpj do emitente
    numero_inicial=1,                            # Número da NF-e inicial a ser inutilizada
    numero_final=2,                              # Número da NF-e final a ser inutilizada
    justificativa='Informar a justificativa',    # Informar a justificativa do pedido de inutilização (min 15 max 255)
    ano=2020,                                    # Informação facultativa
    serie='001')                                 # Informação facultativa

print(envio.text)
```

Obs: Emissores CPF ainda não podem enviar este tipo de evento.


[Voltar](https://github.com/leotada/PyNFe/wiki)