# Exemplo fictício: rede Farmavida

Uma rede de farmácias de bairro (fictícia) com 14 decisões de expansão entre 2022 e 2025. Use para ver o método funcionando antes de enviar os seus dados.

## Entrada
- [`casos.csv`](entrada/casos.csv): os 14 casos, com variáveis, decisão, motivo registrado e desempenho posterior.
- [`politica-de-expansao-2021.md`](entrada/politica-de-expansao-2021.md): os critérios escritos.
- [`dossie-F-07.md`](entrada/dossie-F-07.md): um dossiê de ponto, como seria um PPT de comitê.
- [`ata-comite-2023-06.md`](entrada/ata-comite-2023-06.md): uma ata de comitê.

## Como rodar
Anexe os quatro arquivos no seu assistente configurado com a skill (ou com o [prompt único](../instrucoes/prompt-unico.md)) e escreva:

> Faça a arqueologia da decisão destes casos.

## Saída esperada
[`relatorio-farmavida.md`](saida/relatorio-farmavida.md). O seu resultado vai variar na redação, mas deve encontrar o mesmo achado central:

- a política manda olhar score e fluxo, mas nenhum dos dois explica as decisões;
- o que decide é aluguel, distância da loja própria e uma variável que ninguém escreveu: o percentual de moradores com 60 anos ou mais.
