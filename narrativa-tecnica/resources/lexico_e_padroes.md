# Manual Léxico e Padrões de Narrativa — Estilo Fidelissauro

Este documento cataloga o vocabulário, as metáforas recorrentes, as estruturas sintáticas e os padrões de raciocínio observados no blog **fidelissauro.dev**.

---

## 1. Glossário e Léxico Assinatura

### Verbos e Expressões de Ação Conceitual
- **Elucidar:** Usado para clarear um conceito ou expor variáveis ocultas (*"Dessa forma, conseguimos elucidar as causas do gargalo sob uma perspectiva orientada a dados"*).
- **Pavimentar:** Usado para criar as fundações de um argumento ou projeto (*"Agora que já pavimentamos a formulação do problema, podemos avançar para os critérios de aceite..."*).
- **Transicionar:** Aplicado com rigor a estados e processos (*"transicionar o estado para AGENDAR_ENTREGA"*).
- **Metrificar:** Ato de transformar sensações ou relatos em números auditáveis (*"precisamos metrificar a degradação para avaliar o comportamento do sistema sob estresse"*).
- **Decompor:** Quebrar abstrações ou monolitos conceituais (*"decompor o desejo inicial em escopo, métrica e critérios verificáveis"*).
- **Trafegar / Transitar:** Deslocamento entre universos distintos (*"trafegar entre boards executivos e técnicos, transportando dados para ambos os lados"*).

### Substantivos e Conceitos Estruturais
- **Cadeira de Staff+ / Especialista:** Não trata o cargo como vaidade, mas como um papel de **tradução de complexidade, assunção de risco e alinhamento**.
- **Blast Radius:** O raio de explosão de uma falha ou decisão.
- **Interrogabilidade:** Capacidade de um sistema ou fluxo ser questionado por meio de telemetria sem exigir adivinhações.
- **Datapoints:** Pontos de dados concretos para ancorar discussões que costumam ser emocionais.
- **Contrato Operacional / Contrato de Trabalho:** Quando uma intenção vaga é convertida em um compromisso técnico auditável.
- **Trade-offs:** A admissão de que nenhuma arquitetura é perfeita e que todo ganho paga um pedágio (de latência, custo, complexidade ou consistência).

---

## 2. Metáforas Operacionais e Padrões de Pensamento

1. **"Tirar todos do prédio em chamas antes de apagar o incêndio"**
   - *Significado:* Durante incidentes, a prioridade máxima é a **mitigação do impacto para o cliente** (rollback, degradação graciosa, desvio de tráfego, corte de recursos secundários), e não descobrir imediatamente a causa raiz do problema sob pressão.

2. **"Abrir o capô"**
   - *Significado:* Sair da visão em blocos de arquitetura e descer ao nível das dependências reais: queries de banco, retries em memória, disputa por locks, saturação de threads e limites de IOPS.

3. **"Desejo Abstrato vs Problema Observável"**
   - *Significado:* Nenhuma equipe de engenharia consegue trabalhar eficientemente com frases como *"a experiência do usuário está lenta"*. É preciso transformar a dor em uma coordenada: *"a chamada X no endpoint Y apresenta p95 de Z segundos durante as horas H"*.

4. **"Não existe bala de prata"**
   - *Significado:* Padrões como Saga, Circuit Breaker, Microserviços ou Event-Driven Architecture não resolvem problemas magicamente; eles apenas trocam um tipo de dor por outro.

---

## 3. O Padrão de Contraste "Antes vs Depois"

Em praticamente todo artigo, há uma evolução explícita da formulação da ideia. Use esta estrutura em 3 degraus:

```markdown
> Nível 1 (O Desejo Ruidoso):
> "A busca de produtos está muito lenta e travando o app."

> Nível 2 (A Especificação Inicial):
> "A consulta ao catálogo de produtos apresenta alta latência e timeouts em períodos promocionais."

> Nível 3 (A Formulação Observável e Auditável):
> "O endpoint de busca textual apresenta p95 de 3,8 segundos quando a taxa de consultas ultrapassa 2.200 RPS, gerando taxa de erro de 6,4% por saturação de conexões no cluster do Elasticsearch e provocando queda de 28% na conversão de produtos pesquisados."
```

---

## 4. O Uso dos Negritos: Rastreabilidade Visual

Para garantir a assinatura visual do Fidelis:
- **Regra:** Nunca coloque parágrafos inteiros em negrito.
- **Regra:** Destaque o núcleo da reflexão ou a conclusão intermediária do parágrafo.
- **Efeito desejado:** Se o leitor rolar a tela rapidamente em 30 segundos, a leitura apenas dos trechos em negrito deve construir um resumo perfeito do texto.
