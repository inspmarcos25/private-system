# Private System (clone) — v1

Reconstrução, por engenharia reversa do vídeo do Augusto Backes ("O Bitcoin pode liquidar todos que apostaram na queda?", 05/12/2026), do painel que ele chama de **Private System**.

## O que foi visto no vídeo
- Abas: Radar · Liquidez · Operar · SOPR · Baleias · Trend · Carteira; seletor Essencial/Completo.
- Liquidez › sub-abas: Squeeze · Squeeze ações · Daytrade · Daytrade Todas Cryptos · RSI Mestre · Daytrade ações · Suportes e resistências · Stops · Ordens.
- Daytrade: dois mapas de liquidação lado a lado (janela curta e longa), apoio/venda com US$, "vácuo", "possível cascata", chance de o preço chegar (1 h / 4 h / 24 h / 1 sem / 1 mês), RSI se o preço for ao nível (semana/dia/4 h/15 min), alerta de 15 min ("falso movimento de baixa") e "nota do seu roteiro" 0–100.
- SOPR › Leitura: SOPR 7 dias, preço de prejuízo extremo, custo médio do curto prazo (est.), gráfico preço × custo com dias-chave, barras de STH-SOPR (BGeometrics real até D-7, depois estimado).

## Fontes (todas chamadas direto do navegador)
| Fonte | Uso |
|---|---|
| Bybit v5 (público) | velas, open interest, funding, long/short, livro, tickers |
| Hyperliquid `/info` | livro agregado, funding e OI da Hyperliquid |
| BGeometrics `bitcoin-data.com/v1` | STH-SOPR e STH realized price (grátis, 7 dias de atraso; cache de 6 h) |

Binance não respondeu da sua rede, por isso a base é Bybit.

## Como os números são calculados
- **Mapa de liquidação**: cada vela em que o OI sobe abre posições (ΔOI × preço), divididas entre long/short pelo corpo da vela e em 5 alavancagens (5x, 10x, 25x, 50x, 100x). Remove o que o preço já atravessou e encolhe pelo OI que fechou. É estimativa (só Bybit); a proporção entre os lados vale mais que o US$ absoluto.
- **Chance de chegar**: princípio da reflexão com a volatilidade horária dos últimos 30 dias.
- **RSI no nível**: RSI 14 recalculado trocando o último fechamento pelo preço do nível.
- **SOPR estimado**: custo do curto prazo = VWAP de 90/120/155 dias (o que errar menos) calibrado na STH realized price; SOPR ≈ 1 + β·(preço/custo − 1), β por mínimos quadrados. Extremos = 5% mais baixos/altos de 3 anos.
- **Nota do roteiro**: liquidez a favor (30) + gatilho RSI 15 min (25) + funding (15) + OI contra o movimento (15) + SOPR extremo (15).

## v1.1 (melhorias vistas de novo no vídeo, 7:21–7:24)
- Daytrade com 8 mapas por horizonte: 1 hora, 4 horas, 1 dia, 1 semana, 1 mês, 3 meses, 6 meses, 1 ano.
- "Acima primeiro / abaixo primeiro" por mapa e Geral (só distância entre as zonas mais próximas).
- Zona acima e abaixo em consenso ("nos N mapas"), com chance de tocar em 4 h e 24 h.
- Seletor de moedas (BTC, ETH, SOL, XRP, NEAR, ONDO, UNI, ZEC, HYPE, AAVE…) e alcance ±3/5/7/15/25/50%.
- Preço em tempo real (WebSocket da Bybit), RSI 14 ao vivo (semana, dia, 4 h, 15 min) e aviso sonoro ao entrar numa zona.
- Livro de ofertas ao vivo (Hyperliquid + Bybit, a cada 5 s): maior parede de venda, maior apoio, "preço na parede" e pressão até ±2%.
- Trend: vela semanal com o preço para fechar verde, virar martelo, fechar acima da semana anterior e fundo mais alto.

## v1.2
- SOPR › Leitura: matriz de SOPR estimado por moeda (4h, diário, semanal, mensal) com faixas leve/alto/extremo e custo médio estimado.
- Liquidez › Daytrade Todas Cryptos: faixa fixa "captura primeiro" das 10 moedas, um mapa por moeda (1 dia ou 1 semana), alcance auto, RSI ao vivo com régua, preços em tempo real e alerta "Tiraram o apoio / a venda" quando uma parede grande some do livro da Hyperliquid sem o preço passar por ela.

## v1.3 — ações americanas
- Liquidez › Daytrade ações e Squeeze ações: NVDA, ANT, MSTR, GOOGL, TSLA, AAPL, INTC, COIN, CRCL, AMZN, META, MSFT, MU, S&P 500 e QQQ.
- Fonte: contratos perpétuos de ações da Bybit (com histórico de OI) e da Hyperliquid (dex xyz). ANT, MU e S&P 500 só existem na Hyperliquid, que não publica histórico de OI: o mapa delas é estimado pelo volume e escalado ao OI atual.
- A alavancagem do modelo respeita o máximo de cada contrato (ex.: ANT 10x).
- Não é o mercado à vista: a bolsa de NY abre das 11h30 às 18h de Brasília e o preço pode pular zonas na abertura.

## Fases
- **v1 (este arquivo)**: Radar, Liquidez (Squeeze, Daytrade, Todas Cryptos, RSI Mestre, Suportes e resistências, Ordens), SOPR (Leitura, Funding e OI), Trend.
- **v2**: Squeeze/Daytrade de ações (brapi para B3, Finnhub para EUA), Stops (níveis de stop prováveis), alertas no navegador quando a nota passar de 70.
- **v3**: Baleias (fluxo on-chain/grandes ordens), Operar (calculadora de posição e risco), Carteira.

## Rodar
Abra `index.html` direto no Chrome, ou publique a pasta como site estático (Netlify). Não precisa de build nem de chave de API.

Ferramenta de leitura de mercado, não recomendação de investimento.
