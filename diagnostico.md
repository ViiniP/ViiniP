# Por que o valor em libras era igual ao valor em euros?

[Conversor](https://viinip.github.io/conversor-de-moedas/) · [Código da versão anterior](https://github.com/ViiniP/conversor-de-moedas/blob/2ea7d12e55c589576061f026774bec3b34ba2591/scripts.js) · [Alteração no Git](https://github.com/ViiniP/conversor-de-moedas/commit/7ec8465f92757d109d80c45757737c328b4ebd8f)

## Sintoma

Ao converter 10 euros e depois 10 libras, a tela exibia **R$ 58,60** nos dois casos. O símbolo da moeda mudava. Como as taxas do projeto são fixas e diferentes, o resultado também deveria mudar.

## Como isolar a causa

1. Mantenha a quantidade em **10** e altere apenas a moeda. Isso evita confundir uma mudança na entrada com uma mudança na taxa.
2. Compare a taxa exibida para cada moeda com as constantes em [scripts.js](https://github.com/ViiniP/conversor-de-moedas/blob/main/scripts.js). O símbolo £ confirma que o formulário reconheceu a seleção.
3. Confira os argumentos enviados à função de conversão. A opção `GBP` enviava a constante `EUR` junto com o símbolo da libra. O erro ocorria antes da multiplicação.

## Correção e verificação

A opção de libra passou a usar `GBP`. O tratamento de erro também passou a capturar a exceção antes de registrá-la.

| Entrada | Taxa de exemplo | Resultado esperado | Teste local |
| --- | ---: | ---: | --- |
| 10 dólares | 5,11 | R$ 51,10 | Passou |
| 10 euros | 5,86 | R$ 58,60 | Passou |
| 10 libras | 6,83 | R$ 68,30 | Passou |

A conferência local executou o JavaScript com os elementos do formulário simulados. Uma falha simulada na exibição do resultado também confirmou que o valor anterior fica oculto e o aviso de erro é chamado.

## Resposta para quem usa a página

> A opção de libra estava usando o valor do euro. A taxa foi corrigida. Para conferir, digite 10, selecione Libra Esterlina e clique em Converter em reais. O valor deve ser R$ 68,30. As taxas desta demonstração são fixas e podem diferir da cotação de hoje.

[Voltar ao perfil](https://github.com/ViiniP)
