# Templates Narrativos — Estilo Fidelissauro

Use estes esqueletos estruturais como ponto de partida para redigir artigos com a mecânica narrativa do blog.

---

## Template 1: Artigo de System Design / Arquitetura Distribuída

```markdown
# System Design - [Nome do Padrão / Solução Arquitetural]

[Parágrafo 1 - Abertura de Campo]: Contextualização pessoal ou de momento de carreira sobre o padrão. Compartilhe um desafio recente em que foi necessário implementar o padrão e o desafio de remover as particularidades da empresa para torná-lo um conhecimento universal.

[Parágrafo 2 - Expectativa e Alinhamento]: Breve frase encorajadora, expressando a felicidade de entregar este capítulo e esperando que sirva de referência para engenheiros que buscam essa profundidade.

---

## O que é [Nome do Padrão]?

[Parágrafo 3 - Definição Funcional]: Explique o conceito em termos de confiabilidade e arquitetura, destacando que o objetivo principal é [ex: consistência, resiliência, isolamento de falha], e **não meramente performance ou moda tecnológica**.

[Parágrafo 4 - Metáfora / Significado Literal]: Explore o termo literal ou a analogia intuitiva que ajuda a fixar o conceito na mente do leitor.

[Parágrafo 5 - Origem Histórica sem Pedantismo]: De onde veio o conceito? Cite o artigo original ou o pesquisador (ex: Garcia-Molina em 1987, Lamport, Kalman). Ressalte: *"Não é costume desta série aprofundar demasiadamente nos detalhes acadêmicos... Porém, vale resgatar a origem para entender o problema original..."*

---

## A Problemática Real: O que acontece quando [Cenário de Caos]?

[Parágrafo 6 - O Cenário Realista]: Introduza um sistema corporativo crível (e-commerce com estoque, locadora de veículos, processador de pagamentos, plataforma de streaming).

> "[Frase ingênua ou comum sobre o fluxo]"

[Parágrafo 7 - A Falha Não-Sistêmica]: Mostre o que acontece quando uma etapa falha por regra de negócio ou timeout, gerando estado inconsistente ou efeito cascata.

---

## As Abordagens Arquiteturais: [Abordagem A] vs [Abordagem B]

[Parágrafo 8 a 12 - Deep Dive Técnico]:
- Detalhe cada abordagem (ex: Orquestrado vs Coreografado, Síncrono vs Assíncrono).
- Use diagramas mentais ou representações textuais de fluxos.
- Explicite as máquinas de estado (`NOVO` → `EM_PROCESSAMENTO` → `CONFIRMADO` ou `FALHA` → `COMPENSADO`).
- Destaque os **trade-offs** de cada uma (complexidade operacional, acoplamento, latência).

---

## Métricas e Observabilidade: O que precisamos monitorar

- Liste métricas essenciais com percentis (p50, p95, p99), throughput e taxas de saturação.
- Explique o que é sintoma vs o que é causa raiz.

---

## TL;DR — Resumo Consolidado

- **Conceito Chave:** ...
- **Quando Usar:** ...
- **Quando Evitar:** ...
- **Trade-off Principal:** ...
- **Métricas Críticas:** ...

[Fechamento pessoal caloroso reforçando que a adoção de boas práticas de arquitetura eleva a senioridade do time e protege o negócio.]
```

---

## Template 2: Staff Framework / Liderança Técnica e Carreira

```markdown
# Staff Framework - [Nome do Método / Conceito]

[Parágrafo 1 - O Desafio da Cadeira]: Reflexão sobre o papel de liderança técnica. Como a senioridade muda de "escrever código" para "tornar o impacto compreensível e influenciar decisões".

[Parágrafo 2 - A Confissão / Abertura de Vulnerabilidade]: Relato de quando você mesmo cometeu um erro ou teve preconceito com o conceito ("achei que era papo de coach até que a realidade me mostrou o contrário").

---

## O Conceito: [Nome do Método]

[Parágrafo 3 - Definição Pragmática]: O que é a técnica e por que ela serve como modelo mental para **transitar entre boards executivos e técnicos**.

> "[Exemplo de frase abstrata ou reclamação típica de diretoria]"

[Parágrafo 4 - O Problema da Abstração]: Por que frases assim não são ignorância da gestão, mas sim um pedido de socorro que cabe ao Staff Engineer traduzir em engenharia auditável.

---

## Framework Mental: Decompondo a Abstração em Perguntas

Apresente as 4 ou 5 perguntas que fatiam a dor:
1. *O que exatamente está ruim? — Delimitando o problema*
2. *O quanto está ruim? — Metrificando com dados de produção*
3. *O quanto é bom? — Estabelecendo critérios de aceite e SLOs*
4. *Onde e sob quais condições acontece? — Investigando dependências*
5. *Até quando precisamos resolver? — Timeboxes e janelas de risco*

[Cada pergunta traz um parágrafo denso com negrito estratégico e um bloco de citação evoluindo a formulação do problema.]

---

## Como eu aplico no meu dia a dia

Exemplos práticos de uso:
- Tracking de iniciativas em repositório pessoal
- One-on-ones com liderança executiva
- Priorização de débitos técnicos e RFCs

---

## TL;DR — De uma Percepção a um Contrato de Execução

- **Percepção Vaga:** ...
- **Problema Observável:** ...
- **Diagnóstico Técnico:** ...
- **Meta Consolidada:** ...
- **Critério de Sucesso:** ...

[Encerramento encorajador sobre o impacto de adotar modelos mentais estruturados na carreira.]
```
