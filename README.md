# Arqueologia da decisão

**Descubra como sua empresa realmente decide onde abrir (e fechar) lojas, a partir dos rastros que as decisões deixaram.**

Este repositório transforma o seu assistente de IA (Claude, ChatGPT, Gemini) num arqueólogo de decisões de expansão. Você entrega os documentos de casos passados, como planilhas, relatórios, PPTs de comitê e dossiês de ponto, junto com a decisão final de cada caso. A IA devolve um mapa explícito da lógica de decisão da empresa: quais variáveis de fato pesaram, quais regras ninguém escreveu, onde a empresa se contradiz e como o sistema de geomarketing atual entrou em cada decisão.

---

## A tese em 30 segundos

Sistemas de geomarketing, quando entram de verdade no processo de decisão, viram memória corporativa. Depois de dezenas ou centenas de aberturas, o sistema passa a fazer parte do jeito como a empresa pensa, e ninguém mais sabe explicar exatamente como.

Por isso trocar de ferramenta dói. Não pela complexidade técnica, mas porque exige **explicitar o que sempre funcionou sem precisar ser explicado**. E entrevistar as pessoas não resolve: perguntar "como você decide?" costuma produzir uma reconstrução racionalizada, não o processo real.

A IA muda o ponto de partida. Em vez de perguntar às pessoas, ela lê os rastros: relatórios antigos, apresentações, listas de lojas abertas e fechadas. A partir deles, reconstrói a estrutura real das decisões. Variáveis que pareciam centrais se mostram irrelevantes, dependências ocultas aparecem, inconsistências diluídas no tempo ficam claras.

Quando o conhecimento implícito fica explícito, a empresa ganha liberdade de movimento: pode revisar suas regras, auditar seus modelos e escolher a ferramenta que quiser sem medo de perder o que construiu.

A tese completa está em [TESE.md](TESE.md).

---

## Use em 1 minuto

**No Claude (claude.ai, app ou Claude Code)**
1. Baixe a pasta [`skill/arqueologia-da-decisao`](skill/arqueologia-da-decisao) como .zip.
2. Em *Configurações > Capacidades > Skills*, envie o .zip.
3. Abra uma conversa, anexe seus documentos e escreva: *"Faça a arqueologia da decisão destes casos."*

**No ChatGPT (GPT personalizado), Claude Projects ou Gemini Gems**
1. Copie o texto de [`instrucoes/instrucoes-do-assistente.md`](instrucoes/instrucoes-do-assistente.md) para o campo de instruções.
2. Envie os arquivos da pasta [`templates`](templates) e [`referencia`](referencia) como conhecimento.
3. Anexe seus casos e peça a análise.

**Sem configurar nada**
Cole o conteúdo de [`instrucoes/prompt-unico.md`](instrucoes/prompt-unico.md) no início de qualquer conversa e anexe os documentos.

Quer ver antes de usar os seus dados? Rode no [exemplo fictício](exemplo) da rede Farmavida.

---

## O que você entrega

| Material | Exemplos | Por que ajuda |
|---|---|---|
| Casos com decisão final | Aprovado, reprovado, adiado, aberta e depois fechada | É a "resposta" que a IA usa para inferir os pesos |
| Dossiês de ponto | PDF ou PPT do comitê de expansão | Mostram o que foi apresentado e o argumento usado |
| Planilhas de análise | Scorecards, estudos de potencial, curvas de maturação | Mostram as variáveis disponíveis no momento da decisão |
| Relatórios e exportações do sistema de geomarketing | Mapas, áreas de influência, relatórios de concorrência | Mostram como a ferramenta foi usada |
| Desempenho posterior (opcional) | Faturamento das lojas abertas, motivo de fechamento | Permite checar se a lógica acertou |

Quanto mais casos, melhor. Com 10 casos já aparecem padrões; com 30 ou mais as regras ficam mais confiáveis. Casos **reprovados** valem tanto quanto os aprovados, porque mostram onde estão os limites.

## O que você recebe

1. **Inventário de casos**: cada caso, sua decisão e as evidências encontradas.
2. **Mapa de variáveis de decisão**: o que realmente pesou, o que foi citado mas não pesou e o que nunca apareceu.
3. **Regras implícitas**: cortes, vetos e combinações que a empresa aplica sem ter escrito.
4. **Inconsistências**: casos parecidos com decisões diferentes, regras que mudaram no tempo, variáveis citadas que não explicam o resultado.
5. **Uso do geomarketing**: em que etapa a ferramenta entrou, quais saídas dela sustentaram decisões e o que é dependência real da ferramenta versus hábito.
6. **Comparativo de estrutura de dados**: cada variável que importa, mapeada para uma estrutura de referência de dados de geomarketing, com lacunas sinalizadas.
7. **Perguntas para o comitê**: as perguntas que a análise tornou inevitáveis, como *"Essa regra ainda faz sentido?"*

Os modelos de cada saída estão em [`templates`](templates).

---

## Privacidade

**Tudo roda dentro do seu próprio assistente de IA.** Este repositório contém apenas instruções e modelos de texto. Não existe servidor, API ou coleta de dados por trás dele. Os documentos que você enviar ficam sujeitos apenas às políticas do assistente que você escolheu (Anthropic, OpenAI, Google) e às configurações da sua conta ou do seu plano corporativo.

Recomendações:
- Use a conta corporativa do assistente, se a sua empresa tiver uma, e confira se o treinamento com seus dados está desativado.
- Se preferir, anonimize nomes de lojas, endereços e valores antes de enviar. A análise funciona com códigos (Loja 014, Ponto B) e faixas de valor.
- Ninguém além de você e do seu assistente vê os seus dados. Nem os autores deste repositório, nem o resultado.

---

## Como a IA faz a inferência

A skill segue cinco passos, descritos em detalhe no [SKILL.md](skill/arqueologia-da-decisao/SKILL.md):

1. **Escavar**: ler cada documento e extrair caso, data, decisão, variáveis citadas e valores.
2. **Catalogar**: montar uma tabela única de casos por variáveis, marcando de onde veio cada dado.
3. **Contrastar**: comparar aprovados com reprovados, procurar cortes e combinações que separam os dois grupos.
4. **Reconstruir**: escrever as regras implícitas com nível de confiança e os casos que as sustentam ou contradizem.
5. **Expor**: listar inconsistências e as perguntas que a empresa precisa responder.

A IA sempre separa **o que os documentos dizem** de **o que ela está inferindo**, e indica o grau de confiança de cada conclusão. Ela não inventa variáveis que não aparecem nos documentos.

---

## Estrutura do repositório

```
arqueologia-da-decisao/
├── README.md                     este arquivo
├── TESE.md                       a tese completa
├── llms.txt                      índice para assistentes de IA
├── skill/arqueologia-da-decisao/
│   └── SKILL.md                  skill para Claude
├── instrucoes/
│   ├── instrucoes-do-assistente.md   para GPTs, Projects e Gems
│   ├── prompt-unico.md               versão de colar e usar
│   └── perguntas-de-seguimento.md    o que perguntar depois do diagnóstico
├── templates/                    modelos das sete saídas
├── referencia/
│   ├── variaveis-de-expansao.md      catálogo de variáveis comuns em expansão
│   └── estrutura-de-referencia.md    estrutura de dados para o comparativo
└── exemplo/                      caso fictício da rede Farmavida
```

---

## Sobre

A tese e este repositório foram escritos por quem passou anos mapeando motivos de ganho e perda de clientes em geomarketing e hoje trabalha na [Mapfry](https://www.mapfry.com/planos), empresa de geomarketing. A ideia veio de ouvir muitos "nãos" que não eram sobre a ferramenta, e sim sobre o medo de perder a memória de decisão da empresa.

O método funciona com qualquer sistema de geomarketing, de qualquer fornecedor, inclusive nenhum. Use, adapte e compartilhe.

Licença: [CC BY 4.0](LICENSE). Contribuições e relatos de uso são bem-vindos nas *Issues*.
