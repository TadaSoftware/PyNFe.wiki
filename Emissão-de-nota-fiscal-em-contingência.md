A contingência de Notas Fiscais Eletrônica (modelo 55) é habilita pelo Estado de Origem para SEFAZ Virtal do RS ou para a SEFAZ Virtual do Ambiente Nacional.

Autorizadores em contingência:
- UF que utilizam a SVC-AN - Sefaz Virtual de Contingência Ambiente Nacional: AC, AL, AP, DF, ES, MG, PA, PB, PI, RJ, RN, RO, RR, RS, SC, SE, SP, TO
- UF que utilizam a SVC-RS - Sefaz Virtual de Contingência Rio Grande do Sul: AM, BA, CE, GO, MA, MS, MT, PE, PR

## Como transmitir a NFe:

**1º passo**: Preencher as informações da nota fiscal eletrônica [como nesse exemplo](https://github.com/TadaSoftware/PyNFe/wiki/Emiss%C3%A3o-de-NFe) e no campo "nota_fiscal.forma_emissao" passar qual a forma da contingência, exemplos:

	2=Contingência FS-IA, com impressão do DANFE em formulário de segurança;
	3=Contingência SCAN (Sistema de Contingência do Ambiente Nacional);
	4=Contingência DPEC (Declaração Prévia da Emissão em Contingência);
	5=Contingência FS-DA, com impressão do DANFE em formulário de segurança;
	6=Contingência SVC-AN (SEFAZ Virtual de Contingência do AN);
	7=Contingência SVC-RS (SEFAZ Virtual de Contingência do RS);
	9=Contingência off-line da NFC-e (as demais opções de contingência são válidas também para a NFC-e).
	Para a NFC-e somente estão disponíveis e são válidas as opções de contingência 5 e 9.


**2º passo**: Ao chamar a serialização, passar o parâmetro "contingencia" com o texto da justificativa, desta forma:

```python
serializador = SerializacaoXML(
    _fonte_dados,
    homologacao=homologacao,
    contingencia="SEFAZ com problemas técnicos habilitada a contingencia"
) 
``` 
 

[Voltar](https://github.com/TadaSoftware/PyNFe/wiki)
