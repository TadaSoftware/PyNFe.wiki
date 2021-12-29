 
Na emissão da nota, [como nesse exemplo](https://github.com/TadaSoftware/PyNFe/wiki/Emiss%C3%A3o-de-NFe), ao chamar a serialização em:

```python
serializador = SerializacaoXML(
    _fonte_dados,
    homologacao=homologacao,
    contingencia="SEFAZ com problemas técnicos habilitada a contingencia"
) 
``` 
Passar o parâmetro "contingencia" com o texto da justificativa.
 
No campo "nota_fiscal.forma_emissao" passar qual a forma da contingência, exemplos:

	2=Contingência FS-IA, com impressão do DANFE em formulário de segurança;
	3=Contingência SCAN (Sistema de Contingência do Ambiente Nacional);
	4=Contingência DPEC (Declaração Prévia da Emissão em Contingência);
	5=Contingência FS-DA, com impressão do DANFE em formulário de segurança;
	6=Contingência SVC-AN (SEFAZ Virtual de Contingência do AN);
	7=Contingência SVC-RS (SEFAZ Virtual de Contingência do RS);
	9=Contingência off-line da NFC-e (as demais opções de contingência são válidas também para a NFC-e).
	Para a NFC-e somente estão disponíveis e são válidas as opções de contingência 5 e 9.


