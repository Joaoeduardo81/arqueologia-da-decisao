# Prompt único (colar e usar)

Para usar sem configurar nada. Cole o texto abaixo no início de uma conversa com qualquer assistente de IA e anexe os documentos dos casos.

---

```text
Quero fazer a "arqueologia da decisão" da minha empresa: reconstruir como decidimos de verdade sobre abertura, recusa e fechamento de pontos, a partir dos documentos de casos passados que vou anexar, cada um com a decisão final.

Regras para você:
- Cite o caso e o arquivo (página, slide ou aba) que sustentam cada conclusão. Separe o que o documento diz do que você infere.
- Não invente variáveis, valores ou decisões. Registre o que estiver ausente.
- Teste se as variáveis citadas realmente separam aprovados de reprovados. Procure também variáveis que parecem pesar sem serem citadas, marcando-as como inferência.
- Dê confiança Alta, Média ou Baixa para cada conclusão, e avise quando a amostra for pequena.
- Seja neutro com o sistema de geomarketing que usamos.

Entregue:
0. Resumo em até 8 linhas: casos, período, 3 variáveis que mais pesam, regra mais forte, inconsistência mais relevante, nível de dependência do sistema atual.
1. Inventário de casos (tabela: caso, local, formato, data, decisão, variáveis citadas, argumento central, saídas do geomarketing, fonte).
2. Mapa de variáveis: presença, valores em aprovados x reprovados, se separa as decisões, papel (Decisiva, Contexto, Fantasma, Oculta), confiança.
3. Regras implícitas: "Se [condição], a empresa [decide X]", com casos que seguem e que violam, tipo (Veto, Corte, Compensação, Contexto), confiança e se está escrita em algum lugar.
4. Inconsistências: casos parecidos com decisões opostas, regras violadas, discurso x prática, mudanças no tempo.
5. Uso do geomarketing: em que etapa entrou, quais saídas sustentaram decisões, o que é lógica da empresa x recurso específico da ferramenta.
6. Comparativo de estrutura de dados: para cada variável que pesou, de onde vem hoje (dado interno, sistema atual, fonte pública, campo) e o que seria preciso para reproduzi-la em qualquer outra ferramenta.
7. De 3 a 7 perguntas para o comitê que a análise tornou inevitáveis.

Se faltar a decisão final de algum caso, pergunte uma vez antes de começar.
```

Para o comparativo de estrutura de dados, anexe também o arquivo [`referencia/estrutura-de-referencia.md`](../referencia/estrutura-de-referencia.md) ou a estrutura de uma ferramenta específica.
