# Estudos concluídos (não operados)

Registro das pesquisas feitas fora do laboratório ao vivo: o que foi testado, como, e a conclusão.
Regra do projeto: só vai ao laboratório o que passar no teste histórico com os parâmetros exatos.

## Ficar vendido na tendência de baixa e swing de correção — 15/12/2026
- **Pergunta:** vender o BTC quando ele está abaixo da média de 50 dias teria aproveitado quedas como a de out–dez/2026 (−44%)?
- **Teste:** BTC diário 2015–dez/2026; 0,05% por lado; funding real desde set/2019 (vendido recebe, comprado paga); sem alavancagem.
- Média 50d só comprada (atual): Sharpe 1,36, pior queda −61%. Comprada e vendida: Sharpe 0,90, pior queda −65%. Só vendida abaixo da média: −7% ao ano, Sharpe 0,08, pior queda −90%.
- Com tamanho pela volatilidade: comprada e vendida, Sharpe 1,17; só vendida, Sharpe 0,31.
- Desde 24/10/2026 a venda teria rendido +65% a +68%, mas no histórico ela ganha nos anos de queda longa (2014, 2018) e perde muito nas correções de anos de alta (2017 −64%, 2024 −25%). Mesmo em 2022 ganhou pouco (+4% a +10%), por causa das altas violentas dentro da queda.
- Swing de correção a favor da tendência (RSI de 2 dias extremo contra a tendência, 7 dias, stop de 2 ATR): Sharpe 0,29 a 0,47. Fraco.
- **Conclusão:** acrescentar a venda à média de 50 dias piora o resultado histórico. A queda atual é o caso favorável, não o típico. Para ganhar na queda, o caminho em teste é o sinal de curto prazo "contra a multidão a favor da tendência" (contas compradas/vendidas), com stop e risco de 2%.

## Abrir compra e venda juntas quando o "tranco em 2h" está muito alto — 10/12/2026
- **Ideia:** com o indicador de tranco em muito alto, abrir as duas pontas com stop; uma estopa cedo e a outra corre para o alvo.
- **Teste:** BTC de 1 minuto (Bitstamp), 2021 a nov/2026; 2.165 momentos de nível muito alto, sem sobreposição; taxas de 0,05% por lado em cada ponta (0,20% no total). Três variantes fixadas antes: stop 0,5 / alvo 1,5; stop 0,5 / sem alvo (2h); stop 1 / alvo 2 (em múltiplos do "tranco" do momento).
- **Resultado:** todas negativas, de −0,16% a −0,19% por evento, iguais nos dois períodos. Antes das taxas, o ganho bruto fica entre zero e +0,05%. As duas pontas estopam juntas (vai e volta) em 32% a 34% dos casos.
- **Comparação:** o filtro melhora a taxa de acerto (39% contra 16% sem filtro), mas não paga o custo de operar as duas pontas. Mesmo com taxa de ordem limitada (0,02% por lado), o resultado continuaria levemente negativo.
- **Conclusão:** reprovada. O indicador diz quando vai mexer, não para onde, e o mercado não continua depois do primeiro movimento o suficiente para compensar o vai e volta.

## Farmacêuticas e produtos revolucionários — 25/11/2026
- **Base:** aprovações de medicamentos novos da FDA (CDER) de 2021 a 2026, mais Wegovy, Zepbound e 6 terapias gênicas (CBER). 202 eventos com ação negociável; retorno da ação descontado o índice do setor (XBI).
- **"Revolucionário" (critério fixado antes de olhar preços):** doença antiga sem solução eficaz + o remédio resolve ou muda o curso + grande peso (muita gente, obesidade) ou doença hereditária. 28 eventos.
- **Resultado (média contra o setor):**
  - Revolucionários: +4,8% nos 20 pregões antes, +1,5% no dia, **−5,6% do 2º ao 20º pregão depois** (36% sobem).
  - Outras pequenas/médias: +3,1% no dia, −4,1% depois.
  - Grandes farmacêuticas: sem reação.
- **Conclusão:** "compra no boato, vende no fato". Revolucionário não significa ação boa depois da aprovação; o preço já contou a história.
- **Limites:** a alta antes só inclui remédios aprovados (faltam as recusas, que derrubam a ação), então não é operável. A queda depois exigiria vender a descoberto biotech americana. Amostra pequena (2021–2026); possível viés de quem classificou; empresas que saíram da bolsa ficaram de fora.

## Ouro — 25/11/2026
- **Base:** ouro futuro (GC=F) diário, 2000–2026, com taxas.
- Segurar o ouro: 10,8% ao ano, Sharpe 0,65, pior queda −44%. **Desde 2013: 5,6% ao ano** (abaixo da Selic).
- Nenhuma regra de tendência ganhou de segurar. O momentum de 6 meses reduz a pior queda para −30%.
- Dólar (−0,40) e juros reais (−0,18) andam contra o ouro no mesmo dia, mas **não antecipam** o dia seguinte.
- Janeiro +3,0% em média (quase significativo, 26 anos). Outros meses e dias da semana: nada.
- **Conclusão:** serve como diversificação (correlação diária com o BTC de 0,05), não como fonte de lucro por regra.

## Volatilidade implícita do BTC (DVOL, Deribit) no indicador de grande movimento — 25/11/2026
- 2021–2026, teste em anos fora do treino.
- Sozinha diz muito: com a implícita bem acima da realizada, 27% de movimentos grandes; abaixo, 9%.
- Somada ao indicador: AUC de 0,665 para 0,687. Melhora em reconhecer a calma, não nos alertas altos.
- **Conclusão:** ganho marginal; não incluída.

## Correlações do BTC com variáveis externas — 24/11/2026
- Retornos diários desde 2017. Nasdaq e S&P: correlação de 0,40 a 0,49 (0,66 a 0,69 nos últimos 90 dias). VIX: −0,38 (−0,55 recente). ETH: 0,83 a 0,92. Dólar, ouro, juros, petróleo e Ibovespa: fracos.
- Nada antecipa o BTC no dia seguinte, exceto o dólar (DXY), de forma fraca (−0,12, significativo desde 2022). Teste como peso na média de 50 dias: pendente.

## Funding extremo — 24/11/2026
- Regra exata do laboratório (percentis de 90 dias, 24h, stop e alvo de 1,5σ), 2019–2026, 523 operações.
- +0,10% por operação, sem significância, negativa em 2024, 2025 e 2026. **Encerrada.**

## Análise técnica clássica e tendência — 23/11/2026
- BTC diário 2015–2026, com taxas, sem otimizar.
- Média de 50 dias: Sharpe 1,36 (o melhor; 1,33 desde 2020). Com tamanho pela volatilidade: pior queda de −61% para −53%.
- Conjunto de 8 regras de tendência: não supera a média de 50.
- RSI, MACD e Bollinger: como tendência viram versões piores da média de 50; como "vender caro / comprar barato", destroem a conta (até −99%).

## Gap de fim de semana — 23/11/2026
- 2015–2026, 219 fins de semana com movimento de 2% ou mais.
- Apostar na volta ao preço de sexta (v1): −0,27% por operação. **Encerrada.**
- Seguir o estouro quando o movimento dobra (v2): +1,1% por operação, 115 casos. **No laboratório.**
- Entrar antes do estouro (no domingo): nenhuma variante confiável. Não usada.
- Segunda-feira: sem padrão de direção.

## Grandes movimentos do BTC — 21/11/2026
- Volume acima do normal e mercado já agitado antecedem movimentos grandes; mercado parado não. Não dá para prever a direção.
- Virou o indicador de grande movimento: no teste fora da amostra, o nível "muito alto" acertou 62%, contra 19% normalmente.
