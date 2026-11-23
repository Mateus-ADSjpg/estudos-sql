# Módulo 05 – Conversão de Dados

## O que aprendi
Nesse módulo aprendi a converter tipos de dados com CAST (e o atalho ::),
como transformar número em texto ou decimal em inteiro. Também aprendi a tratar
valores nulos com COALESCE, que troca o NULL por outro valor, e o NULLIF,
que faz o contrário: transforma um valor em NULL.

## Onde travei
Confundi o CAST com o COALESCE no começo, mas a lógica foi tranquila.
O jeito que achei para lembrar: CAST muda o tipo do dado, COALESCE troca o NULL.

## O que descobri
- Converter decimal para inteiro com CAST arredonda (49,90 vira 50). Para só cortar os centavos é o TRUNC
- Antes de fazer uma conta, preciso entender o que a coluna significa. No meu banco o valor_total
  já inclui frete e desconto, então somar de novo contaria duas vezes