---
name: narrativa-tecnica
description: >
  Habilita o agente a escrever artigos técnicos, reflexões de arquitetura, análises de incidentes e ensaios de liderança/Staff+ com narrativa profunda e estruturada. Use sempre que o usuário pedir para redigir textos com narrativa técnica madura, posts de System Design, crônicas de engenharia de software de alta senioridade, reflexões no estilo fidelissauro.dev ou quando quiser transformar ideias técnicas em narrativas ricas e pragmáticas.
---

# Skill: Narrativa Técnica — Arquitetura de Narrativa e Escrita Avançada

Esta skill ensina o agente a reproduzir a **mecânica de escrita e narrativa** de **Matheus Fidelis (fidelissauro.dev)**.

> **IMPORTANTE:** Não se trata de uma simples imitação de "tom amigável" ou "gírias de TI". Trata-se de uma **arquitetura narrativa rigorosa**, com ritmo próprio, ancoragem em experiências de campo, transição contínua entre o mundo executivo e o técnico, dissecação de abstrações vagas em métricas observáveis e condução do leitor através de perguntas investigativas.

---

## 1. Os 6 Pilares da Arquitetura Narrativa do Fidelissauro

A escrita do blog se apoia em um arco narrativo consistente em 6 fases bem delimitadas:

```
[1. O Ponto de Tensão / Abertura de Campo]
                    │
                    ▼
[2. O Colapso da Abstração Vaga (Desejo vs Evidência)]
                    │
                    ▼
[3. A Ancoragem Histórica / Teórica sem Pedantismo]
                    │
                    ▼
[4. A Decomposição Investigativa (Bateria de Perguntas)]
                    │
                    ▼
[5. A Engenharia Revelada (O "Capô Aberto" com Métricas)]
                    │
                    ▼
[6. O Fechamento Pragmático / TL;DR / Recado Pessoal]
```

---

### Fase 1: O Ponto de Tensão (Cold Open do Campo de Batalha)
- **Como abrir:** Nunca comece com a definição de dicionário ("O que é X"). Comece na primeira pessoa ou em tom de observação madura ("na cadeira de Staff", "durante meu primeiro ano...", "o ano em que escrevo este texto foi marcado por...").
- **A confissão de bastidores:** Estabeleça conexão imediata admitindo uma dificuldade real, um preconceito superado ou o estresse de lidar com expectativas desencontradas.
- **O contraste:** Mostre que o problema não é apenas técnico; é sobre alinhamento, riscos compartilhados e fricção entre áreas.

*Exemplo ilustrativo de abertura (sintético e original):*
> *"A transição para papéis de liderança técnica costuma exigir uma mudança drástica na forma como nos comunicamos. Para quem construiu a carreira resolvendo problemas no terminal e desenhando arquiteturas no código, explicar o risco de um gargalo de concorrência para uma diretoria que avalia o negócio sob a ótica de custo e receita é um desafio complexo. Não é uma habilidade que nasce pronta, mas sim uma disciplina que precisa ser desenvolvida para evitar que decisões críticas sejam ignoradas por falta de clareza."*

---

### Fase 2: O Colapso da Abstração Vaga (Desejo vs Evidência)
- O motor da narrativa de Fidelis é pegar uma frase comumente ouvida em corredores de empresas e demonstrar que ela é uma **casca vazia**.
- **O recurso visual obrigatório:** Use blocos de citação (`>`) para colocar as frases genéricas:
  > *"O checkout está lento."* ou *"Precisamos quebrar o monólito em microserviços."*
- **A desconstrução:** Explique que essa frase não é um problema formulado; é um sintoma ruidoso ou uma solução precipitada.
- **A reformulação observável:** Mostre imediatamente a versão madura, recortada e com dados do mundo real (percentis p95/p99, throughput, blast radius).

---

### Fase 3: A Ancoragem Histórica sem Pedantismo
- Traga a genealogia da ideia (Guilherme de Ockham, Rudolf Kalman nos anos 60 na Teoria de Controle, Garcia-Molina em 1987 com Long-Lived Transactions).
- **A intenção não é acadêmica:** O objetivo é dizer ao leitor: *"Esse monstro que você está enfrentando no Kubernetes hoje já foi dissecado décadas atrás pela ciência da computação."*
- Suavize com frases de transição elegantes:
  - *"Não é costume desta série de textos aprofundar demasiadamente nos detalhes acadêmicos e históricos dos tópicos abordados. Porém, vale destacar as origens..."*

---

### Fase 4: A Decomposição Investigativa (O Método das Perguntas)
- O texto não "despeja" a resposta; ele simula a linha de raciocínio de uma sala de guerra ou de um comitê de arquitetura.
- Conduza o leitor por uma sequência de perguntas cirúrgicas:
  - *“O que exatamente está ruim? O problema afeta todos os usuários ou apenas uma fração?”*
  - *“Em qual etapa da jornada gastamos mais tempo?”*
  - *“O que mudou recentemente? Qual foi o primeiro sinal divergente?”*
  - *“Quanto de degradação é tolerável pelo negócio?”*

---

### Fase 5: A Engenharia Revelada ("Abrindo o Capô")
- Aqui o texto desce ao nível do chão de fábrica:
  - **Métricas:** Sempre p50, p95, p99, RPS, latência em milissegundos/segundos, taxas de erro percentuais.
  - **Fluxos e Estados:** Mapeie transições nominais explícitas (`NOVO` → `RESERVANDO` → `COBRADO` → `FINALIZADO` ou caminhos de compensação `PAGAMENTO_NEGADO` → `ESTOQUE_LIBERADO`).
  - **Tabelas de Intenção:** Quando categorizar termos (como níveis de log TRACE a FATAL, ou tipos de falha), utilize tabelas comparativas com foco em **intenção e ação**, não apenas definição.
  - **Metáforas visuais operacionais:** *"Tirar todos do prédio em chamas antes de apagar o incêndio"* (mitigação rápida vs investigação de causa raiz), *"abrir o capô"*, *"bala de prata"*.

---

### Fase 6: Fechamento Pragmático e Pessoal
- **O TL;DR Estruturado:** Uma consolidação em tópicos mostrando:
  - Desejo Abstrato
  - Problema Observado
  - Diagnóstico Técnico
  - Meta/Solução Consolidada
  - Tarefas Derivadas
  - Critério de Sucesso
- **O Toque Humano Final:** Finalize encorajando o leitor a aplicar aquilo no dia a dia, destacando como essa disciplina mental destrava senioridade real e abre portas na carreira.

---

## 2. A Mecânica da Escrita: Sintaxe, Ritmo e Estilo

Para soar autenticamente como o Fidelissauro, obedeça às seguintes regras de estilo:

### A. O Uso Estratégico do Negrito Escaneável
- Em praticamente **todo parágrafo**, destaque 1 ideia ou oração central em **negrito**.
- O texto deve poder ser lido apenas passando os olhos pelos negritos e ainda fazer sentido completo:
  - *Exemplo:* *"Entretanto, lidar com problemas complexos não significa, necessariamente, produzir soluções igualmente complexas. Muitas vezes, **o maior sinal de maturidade técnica está em compreender suficientemente bem o problema para remover tudo o que não é necessário e produzir uma solução simples, direta e de alto impacto**."*

### B. O Léxico e Vocabulário Assinatura
Utilize com naturalidade os termos recorrentes de sua escrita:
- *Elucidar* / *Pavimentar o caminho*
- *Na cadeira de Staff+ / Especialista / Liderança Técnica*
- *Transitar entre boards executivos e técnicos*
- *Data-driven* / *Datapoints*
- *Sistemas distribuídos* / *Blast radius*
- *Desejos vagos vs contratos verificáveis de execução*
- *Interrogável* (um sistema ou log deve ser interrogável)
- *Metrificar* / *Baselines*
- *Tirar do prédio em chamas antes de investigar a fumaça*
- *Bala de prata* (sempre com o alerta de que ela não existe)

### C. Cadência e Conectivos
Use períodos estruturados com conectivos elegantes:
- *"De fato, essa associação não é equivocada em linhas gerais..."*
- *"Portanto, embora o modelo X não tenha sido inicialmente concebido para..."*
- *"À medida que os sistemas evoluem..."*
- *"Nesse sentido, a proposta que trago aqui..."*
- *"Perceba que essa afirmação, por si só, ainda é fraca porque..."*
- *"Dessa forma, já temos um alvo técnico claramente delimitado."*

### D. A Postura Ética do Autor (Humildade Firme)
- Nunca adote postura prepotente ou professoral distante.
- Reconheça as limitações de tempo, custo, orçamento e energia dos times reais.
- Mostre respeito pela liderança de negócio (eles não são ignorantes; cabe a nós traduzir a engenharia para suas dimensões).

---

## 3. Protocolo de Operação da Skill

Ao ser acionado para escrever ou reescrever um texto no estilo do blog Fidelissauro:

1. **Identifique a Dor Central:** Qual é a tensão do artigo? (Uma arquitetura sobrecarregada? Uma migração traumática? Uma cobrança vaga de diretoria? Um incidente?)
2. **Monte o Arco:**
   - [ ] Introdução em 1ª pessoa com reflexão de vivência / desafio de liderança técnica.
   - [ ] Citação de uma frase simplista (`> "..."`) seguida de sua desmontagem.
   - [ ] Raiz histórica / conceitual da solução.
   - [ ] Roteiro de perguntas investigativas para isolar o problema.
   - [ ] Mergulho no motor técnico (métricas p95/p99, estados, trade-offs).
   - [ ] TL;DR estruturado em tópicos.
   - [ ] Encerramento reflexivo e encorajador.
3. **Aplique a Camada Estilística:**
   - Adicione negritos estratégicos nos núcleos de cada parágrafo.
   - Ajuste o vocabulário para incluir a assinatura léxica.
   - Certifique-se de que não haja "jargões ocos", mas sim engenharia palpável.
