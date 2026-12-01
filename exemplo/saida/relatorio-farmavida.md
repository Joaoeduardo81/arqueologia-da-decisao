# Arqueologia da decisão · Rede Farmavida (exemplo fictício)

*Saída gerada a partir dos arquivos em `exemplo/entrada`. Empresa, cidades e números são fictícios.*

## Resumo

- **14 casos** de março de 2022 a março de 2025: 7 aprovados, 7 reprovados. Desempenho posterior disponível para os 7 aprovados.
- **Variáveis que mais pesam:** distância da loja própria mais próxima, aluguel sobre faturamento previsto e **percentual de moradores com 60 anos ou mais**, que nunca aparece nos critérios escritos.
- **Regra mais forte:** aluguel acima de 12% do faturamento previsto reprova o ponto (2 de 2 casos, nenhuma exceção, escrita na política).
- **Inconsistência mais relevante:** a política exige score acima de 70, mas o score médio dos reprovados (80,9) é maior que o dos aprovados (71,4). As três lojas aprovadas com score abaixo de 70 superaram a previsão.
- **Dependência do sistema atual:** alta no discurso, baixa na decisão. O score do sistema abre todo dossiê, mas não explica as decisões. O que explica são dados demográficos, distância e aluguel, que qualquer ferramenta com os dados certos reproduz.

---

## 1. Inventário de casos

| Caso | Cidade | Formato | Data | Decisão | Argumento central | Fonte |
|---|---|---|---|---|---|---|
| F-01 | Campinas | rua | 2022-03 | Aprovado | "score alto e fluxo forte" | casos.csv |
| F-02 | Campinas | shopping | 2022-05 | Reprovado | "ponto não convenceu o comitê" | casos.csv |
| F-03 | Sorocaba | rua | 2022-08 | Reprovado | "canibalização com a loja Centro" | casos.csv |
| F-04 | Sorocaba | rua | 2022-11 | Aprovado | "hospital a 200 m" | casos.csv |
| F-05 | Jundiaí | rua | 2023-02 | Reprovado | "aluguel acima do teto" | casos.csv |
| F-06 | Jundiaí | galeria | 2023-04 | Aprovado | não registrado | casos.csv; ata 2023-06 |
| F-07 | Piracicaba | rua | 2023-06 | Reprovado | "perfil do bairro" / "bairro muito jovem" | casos.csv; dossiê F-07; ata 2023-06 |
| F-08 | Piracicaba | rua | 2023-09 | Aprovado | "público sênior forte" | casos.csv |
| F-09 | Campinas | rua | 2023-10 | Aprovado | "oportunidade: ponto de concorrente que fechou" | casos.csv |
| F-10 | Ribeirão Preto | shopping | 2024-02 | Reprovado | "aluguel" | casos.csv |
| F-11 | Ribeirão Preto | rua | 2024-05 | Aprovado | não registrado | casos.csv |
| F-12 | Limeira | rua | 2024-08 | Aprovado | "cidade nova, sem concorrência forte" | casos.csv |
| F-13 | Limeira | shopping | 2024-11 | Reprovado | não registrado | casos.csv |
| F-14 | Americana | rua | 2025-03 | Reprovado | "canibalização" | casos.csv |

**Qualidade do material:** variáveis quantitativas completas nos 14 casos. Motivo não registrado em 3 casos (F-06, F-11, F-13), apesar de a política exigir. Saídas do sistema presentes em todos os dossiês: score, área de influência de 10 minutos a pé e mapa de concorrência.

## 2. Mapa de variáveis de decisão

| Variável | Aprovados (média) | Reprovados (média) | Separa? | Papel | Confiança |
|---|---|---|---|---|---|
| % 60 anos ou mais | 22,3% (mín. 20%) | 17,3% | Sim | **Oculta** | Média |
| Distância da loja própria | 2,5 km (só F-09 abaixo de 1,2) | 2,6 km (2 casos abaixo de 1,2) | Sim, como veto | Decisiva | Média |
| Aluguel / faturamento previsto | 9,3% (máx. 11%) | 10,8% (2 casos acima de 12%) | Sim, como veto | Decisiva | Alta |
| Score do sistema | 71,4 | 80,9 | Não (inverso) | **Fantasma** | Alta |
| Fluxo de pedestres | 2 alto, 4 médio, 1 baixo | 7 alto | Não (inverso) | **Fantasma** | Média |
| Renda média | R$ 3.986 | R$ 4.657 | Não | Fantasma | Média |
| População na área (10 min) | 27 mil | 27,3 mil | Não | Contexto (piso nunca testado) | Baixa |
| Concorrentes em 300 m | 2,1 | 1,7 | Não | Fantasma | Média |
| Formato shopping | 0 de 3 aprovados | 3 de 3 reprovados | Parcial | Contexto | Baixa |

**As variáveis que mais pesam**
1. **% de moradores com 60 anos ou mais.** Todos os aprovados têm 20% ou mais. Os três casos reprovados sem motivo claro (F-02, F-07, F-13) estão entre 14% e 16%. A variável só aparece em anexos exportados do sistema (dossiê F-07, anexo A), nunca no argumento. A ata de junho de 2023 traduz a mesma coisa em linguagem de comitê: "bairro muito jovem".
2. **Distância da loja própria.** Abaixo de 1,2 km o ponto é reprovado por canibalização (F-03, F-14). A única exceção (F-09) fechou 15 meses depois da aprovação.
3. **Aluguel sobre faturamento previsto.** Os dois casos acima de 12% foram reprovados; nenhum aprovado passou de 11%.

**Variáveis citadas que não explicam o resultado**
- **Score do sistema:** está no primeiro slide de todo dossiê e na política, mas é mais alto nos reprovados. Sete reprovados tinham score acima de 70.
- **Fluxo de pedestres alto:** a política o prefere, mas os 7 reprovados tinham fluxo alto e 5 dos 7 aprovados tinham fluxo médio ou baixo.

**Padronização feita:** "perfil do bairro", "bairro muito jovem" e "público sênior forte" foram lidos como referências à mesma variável (percentual de 60 anos ou mais). Isso é inferência, apoiada no anexo do dossiê F-07 e na ata.

## 3. Regras implícitas

> **R1. Teto de aluguel**
> **Se** o aluguel passa de 12% do faturamento previsto, **a empresa** reprova.
> **Tipo:** Veto · **Seguem:** 2 (F-05, F-10) · **Violam:** 0
> **Confiança:** Alta, porque está escrita e não tem exceção nos 14 casos, embora só 2 casos testem o limite.
> **Escrita?** Sim, política 2021, item 3. **Depende do sistema atual?** Não.

> **R2. Distância mínima da rede própria**
> **Se** a loja própria mais próxima está a menos de 1,2 km, **a empresa** reprova.
> **Tipo:** Veto · **Seguem:** 2 (F-03, F-14) · **Violam:** 1 (F-09, que fechou)
> **Confiança:** Média, porque são só 3 casos, mas a exceção confirma o risco.
> **Escrita?** Parcialmente: a política diz "avaliar caso a caso". O corte de 1,2 km não está escrito. **Depende do sistema atual?** Não; exige a base de lojas e um cálculo de distância.

> **R3. Público sênior**
> **Se** menos de 17% dos moradores da área têm 60 anos ou mais, **a empresa** reprova, mesmo com score e fluxo altos.
> **Tipo:** Veto · **Seguem:** 3 (F-02, F-07, F-13) · **Violam:** 0. Todos os aprovados têm 20% ou mais.
> **Confiança:** Média, porque o padrão é limpo, mas a amostra é pequena. Entre 17% e 20% não há aprovações (F-03, F-10, F-14 foram reprovados por outros motivos), então o corte real pode estar mais perto de 20%.
> **Escrita?** Não. **Depende do sistema atual?** Não; é dado censitário.

> **R4. Shopping**
> **Se** o ponto é em shopping, **a empresa** tende a reprovar.
> **Tipo:** Contexto · **Seguem:** 3 · **Violam:** 0
> **Confiança:** Baixa, porque os 3 casos são explicados por R1 ou R3. Pode ser coincidência.
> **Escrita?** Não.

> **R5. População mínima de 20 mil**
> Escrita na política, mas nunca testada: todos os 14 pontos tinham 21 mil ou mais. Não é possível dizer se pesa.

**Ordem em que as regras parecem ser aplicadas:** R1 e R2 funcionam como filtros objetivos e aparecem nos motivos registrados. R3 é aplicada no comitê, de forma subjetiva, e aparece como "perfil do bairro" ou fica sem registro.

## 4. Inconsistências

**Casos parecidos, decisões opostas**
| Par | Semelhanças | Diferença relevante | Decisões | Explicação registrada? |
|---|---|---|---|---|
| F-01 x F-02 | Campinas, população e fluxo parecidos, F-02 com score maior (85 x 82) | % 60+ de 21% x 14%; shopping | Aprovado x Reprovado | Não ("não convenceu") |
| F-09 x F-03 e F-14 | Distância da loja própria abaixo de 1,2 km | F-09 era "oportunidade" | Aprovado x Reprovado | Sim, mas F-09 fechou com faturamento 38% abaixo do previsto |

**Discurso x prática**
- A política e os dossiês tratam o score acima de 70 como critério. Na prática, 3 lojas foram aprovadas abaixo de 70 (F-04, F-08, F-12) e superaram a previsão em 8,5% em média. As 3 aprovadas acima de 70 que seguem abertas superaram em 4,6%. Amostra pequena, mas o sinal é o oposto do que a política sugere.
- A política prefere fluxo alto. Nenhum reprovado tinha fluxo médio ou baixo.

**Registro**
- 3 decisões sem motivo (F-06, F-11, F-13), contra a regra do próprio rito.
- A ata de junho de 2023 pediu para formalizar "perfil do bairro". Não há registro de que isso tenha acontecido.

**Hipótese para o que não fecha**
- F-09 sugere que oportunidades de mercado (ponto de concorrente que fechou) passam por cima das regras. Vale confirmar com o comitê se isso é política ou exceção.

## 5. Uso do sistema de geomarketing

| Etapa | Usado? | Saídas usadas | Peso na decisão |
|---|---|---|---|
| Prospecção / triagem | Sim | Score, área de influência | Baixo: o score não separa decisões |
| Análise do ponto | Sim | Demografia, concorrência, distância da rede | Alto: R2 e R3 vêm daqui |
| Comitê | Sim | Score e mapa no slide 1 | Baixo no resultado, alto na narrativa |
| Pós-abertura | Não há evidência | Nenhuma | Nenhum |

**Lógica da empresa x recurso da ferramenta**
| Elemento | Lógica da empresa | Recurso específico do sistema | Observação |
|---|---|---|---|
| Teto de aluguel (R1) | Sim | Não | Dado do imóvel |
| Distância mínima (R2) | Sim | Não | Base de lojas + distância |
| Público sênior (R3) | Sim | Não | Dado censitário, já exportado em anexo |
| Score de potencial | Não | Sim | Fórmula não documentada. Como não pesa nas decisões, o risco de perdê-lo é baixo |
| Área de 10 min a pé | Sim | Parcial | Isócrona padrão, reproduzível |

**Nível de dependência do sistema atual: Baixo na decisão, Alto no discurso.** A rede decide com três variáveis reproduzíveis. A dependência real é de hábito: o score organiza a apresentação e dá segurança ao comitê, mas não muda o resultado.

**O que documentar antes de qualquer troca:** o corte de distância (R2), o critério de público sênior (R3) e a base de lojas com previsto x realizado.

## 6. Comparativo de estrutura de dados

Referência: `referencia/estrutura-de-referencia.md`.

| Variável que pesou | Origem hoje | Categoria de referência | Status | O que é preciso para reproduzir |
|---|---|---|---|---|
| % 60 anos ou mais | Sistema atual (dado censitário) | Perfil demográfico · População por faixa etária | Coberta | Somar as faixas de 60+ dentro da área de influência |
| Distância da loja própria | Sistema atual + base interna | Importação e mapeamento de endereços; Análise de sobreposição e canibalização | Coberta | Importar a base de lojas próprias; o corte de 1,2 km vira critério explícito |
| Aluguel / faturamento previsto | Dado interno (imóvel) | Sem categoria equivalente | Lacuna | Continua como dado interno do dossiê; registrar no histórico de casos |
| Faturamento previsto | Sistema atual (modelo proprietário) | Potencial de consumo por categoria; Critérios personalizados de expansão | Coberta com adaptação | Recalibrar com o realizado das lojas abertas; o score antigo não é reproduzido |
| Área de 10 min a pé | Sistema atual | Áreas de influência e territórios | Coberta | Definir a mesma área (10 min a pé) |
| Previsto x realizado | Dado interno | Análise de desempenho da rede | Coberta com adaptação | Importar faturamento mensal por loja |
| Regras R1 a R3 aplicadas a pontos novos | Comitê, de forma manual | Critérios personalizados de expansão; Avaliação de pontos comerciais | Coberta | Cadastrar as regras como critérios explícitos |

**Resumo:** 4 cobertas, 2 cobertas com adaptação, 1 lacuna (aluguel, que é dado interno do imóvel e fica no dossiê de qualquer forma).

**O que não se perde:** as três regras que de fato decidem ficaram explícitas e dependem de dados públicos ou internos. O score proprietário é a única peça que não seria reproduzida, e ele não explica as decisões.

## 7. Perguntas para o comitê

1. **Essa regra ainda faz sentido?** O score acima de 70 está na política, mas os reprovados têm score maior que os aprovados. Ele deve continuar como critério?
2. **Esse modelo reflete a realidade atual?** As lojas aprovadas com score baixo superaram a previsão. O modelo de potencial subestima pontos de bairro com público sênior?
3. **Essa variável realmente explica o resultado?** Fluxo alto aparece em todos os reprovados. A preferência por fluxo alto ainda vale para farmácia de bairro?
4. "Perfil do bairro" quer dizer percentual de 60 anos ou mais? Se sim, qual é o corte: 17% ou 20%?
5. "Oportunidade" pode passar por cima da distância mínima? O caso F-09 diz que não.
6. Por que três decisões ficaram sem motivo registrado?

**Próximos passos sugeridos**
- Formalizar R1, R2 e R3 num checklist de comitê.
- Incluir % 60+ e distância da rede no slide 1 do dossiê, no lugar do score.
- Registrar o motivo de toda recusa.
