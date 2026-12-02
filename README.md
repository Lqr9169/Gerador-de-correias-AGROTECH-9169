# Gerador de correias AGROTECH 9169

Gerador de correias dentadas para impressão 3D em TPU, feito pela equipe **agrotech#9169** (FRC, Várzea Grande - MT).

Roda direto no navegador, sem instalar nada.

**Acesse:** https://lqr9169.github.io/Gerador-de-correias-AGROTECH-9169/

## O que ele faz

- Calcula quantos dentes a correia precisa a partir das duas polias e da distância entre eixos.
- Avalia a distância que você digitou: diz se a correia fica perfeita, frouxa ou apertada, e mostra a distância exata para cada número de dentes.
- Desenha a transmissão em escala e o perfil do dente.
- Calcula o diâmetro primitivo e o externo das polias.
- Gera o arquivo **STL** do anel fechado, pronto para o fatiador, e uma amostra de 3 mm para testar o encaixe.
- Ajusta a espessura da base e a folga do dente conforme o material: TPU 85A, 95A, 98A ou 65D.

## Perfis suportados

| Perfil | Passo |
|---|---|
| HTD 5 mm | 5,00 mm |
| HTD 3 mm | 3,00 mm |
| GT2 | 2,00 mm |
| GT3 | 3,00 mm |
| XL | 5,08 mm (1/5") |

Os perfis dos dentes são aproximações dos padrões comerciais. Imprima a amostra de teste e ajuste a folga antes de imprimir a correia final.

## Como usar

Abra o [gerador](https://lqr9169.github.io/Gerador-de-correias-AGROTECH-9169/), informe as medidas e clique em **Baixar STL da correia**.

Para rodar localmente, basta abrir o `index.html` no navegador.

## Dicas de impressão

- 100% de preenchimento, 20 a 30 mm/s e retração baixa ou desligada.
- Imprima a peça deitada, como o arquivo já vem.
- Correias impressas servem para intake, esteiras e mecanismos leves. Em tração e elevador, use correia comercial com cordões de reforço.
