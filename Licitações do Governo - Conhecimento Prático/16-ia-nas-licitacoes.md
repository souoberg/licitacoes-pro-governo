---
título: "IA Aplicada a Licitações"
módulo: "16 — IA nas licitações"
aulas_origem:
  - "16.1 — Boas-vindas à IA"
  - "16.2 — Esclarecimentos e Impugnação"
  - "16.3 — Recursos e Contrarrazões"
  - "16.4 — Fornecedores com IA"
  - "16.5 — Análise de Edital com IA"
  - "16.6 — Dilações de Prazo com IA"
tags: [ia, chatgpt, prompts, pecas-juridicas, fornecedores, analise-de-edital, dilacao-de-prazo]
nível: intermediário
---

# 16 — IA Aplicada a Licitações

**Em uma frase:** O módulo ensina a operar o ChatGPT como assistente de licitação — criando, testando e reaproveitando prompts para redigir esclarecimento, impugnação, recurso e contrarrazão, garimpar fornecedores, analisar editais e pedir dilação de prazo — sempre com conferência humana do que a IA devolve.

**O que este módulo entrega:**
- O ciclo de trabalho com IA que o instrutor repete em todas as aulas: pedir o prompt antes da peça, descrever a situação, criticar a saída, pedir melhoria específica, congelar o formato que funcionou e salvar o prompt para reutilizar.
- Prompts para as quatro peças jurídicas: esclarecimento, impugnação (com auditoria de jurisprudência em dois passos), recurso e contrarrazão.
- Dois fluxos de garimpagem de fornecedores: por preço e cobertura, e por histórico comprovado em licitações.
- Um prompt completo de análise de edital, com estrutura visual fixa e regras anti-invenção, mais o prompt de documentação e modelos de declaração.
- Um fluxo de dilação de prazo com fundamentação legal, pedido de data específica e lista de provas.
- Os alertas que o instrutor repete: alucinação de jurisprudência, informação desatualizada, saída incompleta e necessidade de revisão por advogado.

**Quando consultar este documento:** para redigir uma peça de licitação com apoio de IA, criar ou melhorar um prompt de licitação, levantar e validar fornecedores de um item, analisar um edital rapidamente e transformar a análise em checklist, ou montar um pedido de dilação de prazo com argumentação e provas.

> ⚠️ **Observação:** as aulas são demonstrações ao vivo no ChatGPT. A íntegra de dois prompts está na descrição das aulas 16.4 e 16.5; os demais foram ditados em voz alta e são aqui transcritos literalmente, com pontuação ajustada e correção apenas de erros inequívocos de reconhecimento de voz. Trechos truncados ou ambíguos estão sinalizados.

> **Dica de ouro:** "Você vai aprender a criar, desenvolver e aprimorar os seus prompts" — a proposta do módulo é independência, não depender de um pacote fechado de prompts.

---

## Método de trabalho com IA (consolidado)
<!-- fonte: Aulas 16.1–16.6 -->

O instrutor não pede a resposta pronta: ele conversa com a IA até o resultado ficar bom e, quando fica, transforma o resultado em prompt reutilizável. O mesmo ciclo aparece nas cinco aulas práticas.

### O ciclo em seis passos
1. **Peça o prompt, não a peça.** O primeiro pedido é sempre um meta-prompt: "me ajuda a criar um prompt para X; depois que chegarmos em um prompt perfeito, eu te explico a minha situação". Aplicado em 16.4 (fornecedores), 16.5 (análise de edital) e 16.6 (dilação).
2. **Descreva a situação com dados de referência.** Órgão, número do processo, item, o que o edital exige e o que está errado. "Sempre referencie o que você quer saber" (16.2); "o mesmo órgão pode ter vários processos".
3. **Aplique e critique a saída.** O instrutor testa ao vivo e diz o que faltou: "você me deu alguns fornecedores desconhecidos e os melhores você não me deu todos" (16.4).
4. **Peça a melhoria nomeando o defeito.** "Me dê jurisprudência e a parte argumentativa"; "transforme em uma peça com desenvolvimento mais claro, argumentação mais sólida e linguagem jurídica" (16.3).
5. **Congele o formato que funcionou.** "Gostei do resultado dessa última busca. Me dê um prompt que faça com que toda vez que eu for procurar, o resultado seja disposto dessa forma" (16.4).
6. **Salve e reutilize.** O instrutor guarda os prompts no próprio controle de processos e no Trello, para colar e só trocar o item (16.4 e 16.5).

### Frases de comando recorrentes
| Objetivo | Frase usada pelo instrutor | Aula |
|---|---|---|
| Criar o prompt antes da peça | "Me ajuda a criar um prompt para solicitar uma dilação de prazo. Depois que chegarmos em um prompt perfeito, vou te explicar a minha situação para que você monte a dilação completa." | 16.6 |
| Melhorar uma saída incompleta | "Você me deu alguns fornecedores desconhecidos e os melhores você não me deu todos. Melhore esse prompt e me dê uma lista com ao menos 10." | 16.4 |
| Congelar o formato aprovado | "Gostei do resultado dessa última busca. Me dê um prompt que faça com que toda vez que eu for procurar, o resultado seja disposto dessa forma." | 16.4 |
| Exigir checagem antes de receber a peça | "Antes de me informar, já verifique cada uma das leis e jurisprudências citadas para não ter risco de você me dar uma informação inexistente." | 16.3 |
| Auditar uma peça pronta | "Analise toda a jurisprudência, artigos citados, revise se as informações, como as do TCU, são realmente verdadeiras e rastreáveis." | 16.2 |
| Reduzir a chance de recusa | "Quais documentos eu poderia enviar para que minha dilação de prazo fosse praticamente impossível de ser negada?" | 16.6 |
| Pedir modelos que já funcionaram | "Me dê contrarrazões parecidas que já foram utilizadas e tiveram sucesso." | 16.3 |
| Reiniciar o contexto entre editais | "Essa é uma nova análise. Esqueça as informações anteriores e reaplique o mesmo prompt, com cuidado para não misturar as informações." | 16.5 |

### Ferramenta
- **ChatGPT** é a IA usada em todas as demonstrações do módulo. Nenhuma outra é citada por nome.
- O instrutor usa a **versão paga**: segundo ele, é a de "maior assertividade", "resposta mais rápida" e "índice de erro um pouco menor".
- A **versão gratuita** "não tem o mesmo nível de assertividade", mas "já vai conseguir te ajudar".
- A justificativa para assinar: "a inteligência artificial é, na verdade, uma ferramenta de trabalho".
- As IAs "estão cada vez mais atualizadas", mas "não quer dizer que ela não cometa erros" — daí a conferência humana em toda peça.

---

## Aula 16.1 — Boas-vindas à IA
<!-- fonte: Aula 16.1 -->

**Resumo:** Aula de abertura do módulo. Promete prompts completos prontos para copiar e colar, disponíveis na descrição de cada aula, e define o objetivo do treinamento: dar independência para criar, desenvolver e aprimorar prompts próprios.

### O que o módulo promete
- **Prompts completos para copiar e colar**, disponíveis embaixo de cada aula, na descrição.
- **Independência**: "você não vai depender só [dos prompts] que a gente tem através dessas aulas".
- **Aplicações citadas**: editais, busca de fornecedores e estratégias.

> ⚠️ **Observação:** a aula tem 42 segundos e não demonstra nenhum prompt; serve apenas como contrato de leitura do módulo.

---

## Aula 16.2 — Esclarecimentos e Impugnação
<!-- fonte: Aula 16.2 -->

**Resumo:** Ensina a usar o ChatGPT para redigir pedido de esclarecimento e impugnação, partindo de duas situações do instrutor: uma lâmpada tubular sem potência e sem modelo, e a exigência de carta de autorização do fabricante que travava a venda de cadeiras. Explica por que o esclarecimento vincula o pregoeiro e mostra, na prática, a IA citando acórdãos que precisam ser auditados.

### As quatro peças e o que o curso entrega para cada uma
| Peça | Para que serve | Prompt no curso |
|---|---|---|
| Esclarecimento | Obter do órgão a informação que falta no edital para cotar e entregar em conformidade | 16.2-A |
| Impugnação | Contestar exigência restritiva, descrição ausente ou cobrança técnica indevida | 16.2-B, com auditoria em 16.2-C e 16.2-D |
| Recurso | Atacar a habilitação ou o julgamento de um concorrente | Sem prompt fixo; prompt de situação em 16.3-A |
| Contrarrazão | Defender a própria habilitação contra recurso de concorrente | Sem prompt fixo; prompt de situação em 16.3-C |

> ⚠️ **Observação:** o instrutor afirma que não cria prompt fixo para recurso e contrarrazão porque "são situações muito específicas" e cada peça tem argumento próprio. Ainda assim, demonstra prompts de situação, registrados na Aula 16.3.

### Caso de uso 1 — Pedido de esclarecimento

| Campo | Detalhe |
|---|---|
| **Objetivo** | Obter do órgão a especificação que falta no edital — no exemplo, potência e modelo da lâmpada — para conseguir cotar e garantir conformidade na entrega |
| **Ferramenta** | ChatGPT para redigir; envio por e-mail ao órgão |
| **Entradas necessárias** | Item a vender; o que o edital não informa; órgão; número do processo; e-mail do órgão |
| **Saída esperada** | Pedido formal e curto: assunto, identificação do processo, justificativa e perguntas objetivas (potência, modelo/padrão, referência técnica) |
| **Como validar** | Conferir órgão, número do processo e item; verificar se o pedido cobre exatamente o dado que falta; manter o tom formal |
| **Riscos e limitações** | Referenciar processo errado (o mesmo órgão pode ter vários); pedir o que já está no edital; a resposta do órgão vincula o processo |

#### Prompt 16.2-A — Pedido de esclarecimento
**Quando usar:** o edital lista o item, mas não dá a especificação necessária para precificar.
**Resultado observado no vídeo:** pedido pronto para copiar, colar no e-mail e enviar; o instrutor não faz nenhuma outra edição.

```text
Chat, vou vender uma lâmpada na licitação. Fala que é tubular, mas não informa quantos watts e nem o modelo.

Faça um pedido de esclarecimento. Esclarecimento formal para enviar para o e-mail da Marinha do Brasil a respeito do processo número 80 de 2025.
```

**Saída esperada (peça gerada no vídeo, reconstruída da narração):**

```text
Assunto: Pedido de esclarecimento — Processo nº 80 — Especificação de lâmpada tubular

Prezados,

Vimos, respeitosamente, solicitar esclarecimentos referentes às especificações técnicas da lâmpada constante no processo nº 80, uma vez que o edital não informa o modelo exato, tampouco a potência do item a ser cotado. Sem tais informações, torna-se inviável garantir plena conformidade com o objeto.

Dessa forma, solicito que seja informado: qual a potência; qual o modelo ou padrão, caso exista; favor informar referência técnica. A resposta é fundamental para garantir a apresentação da proposta compatível com a real necessidade da administração pública.
```

> ⚠️ **Observação:** a peça acima foi lida em voz alta pelo instrutor na tela; a transcrição tem erros de ASR ("aprezados", "venham respeitosamente solicitar") corrigidos para a forma padrão.

#### Por que o esclarecimento é considerado peça jurídica
- Todo esclarecimento feito no processo é registrado e disponibilizado pelo órgão.
- A resposta do pregoeiro, enviada por e-mail, **vincula o processo**: "não tem como depois o pregoeiro voltar atrás e falar 'ah, não era essa que eu queria'".
- A partir da resposta, aquela informação passa a fazer parte formal do processo.
- Exemplo dado pelo instrutor (hipotético): o órgão responde que "é uma lâmpada T5, 50 watts" — e essa passa a ser a referência vinculante.

> **Dica de ouro:** "Sempre referencie o que você quer saber. Não adianta você mandar um esclarecimento lá no órgão e não falar qual é o material, qual é o seu objetivo, qual é o órgão, qual é o número do processo."

### Caso de uso 2 — Impugnação

**Contexto do instrutor:** na revenda de cadeiras, a exigência de carta de autorização do fabricante impedia a venda. Como o fabricante escolhe quem recebe a carta, ele passa a decidir, na prática, quem pode vencer — o que direciona o resultado.

| Campo | Detalhe |
|---|---|
| **Objetivo** | Contestar a exigência de carta de autorização do fabricante que restringe a participação e direciona o vencedor |
| **Ferramenta** | ChatGPT |
| **Entradas necessárias** | Motivo da impugnação; produto e nicho; órgão; número do processo; na segunda rodada, a própria peça gerada para auditoria |
| **Saída esperada** | Peça com endereçamento, legitimidade e tempestividade, fatos, direito e jurisprudência |
| **Como validar** | Rodar 16.2-C (auditoria) e 16.2-D (refazer só com o que é verificável); conferir cada acórdão citado antes de protocolar |
| **Riscos e limitações** | Acórdão inexistente ou desatualizado; impugnar exigência legítima; a IA pode afirmar que verificou sem ter verificado |

#### Prompt 16.2-B — Impugnação de exigência de carta de fabricante
**Quando usar:** o edital exige carta, declaração ou credenciamento emitido pelo fabricante, e esse documento é distribuído de forma discricionária.

```text
Chat, preciso impugnar uma exigência de carta de fabricante, pois quero vender cadeiras no edital, e o fabricante escolhe quem recebe essa carta, ocorrendo assim uma direção do vencedor do processo por parte da empresa fornecedora.

Quero que monte a impugnação para a Marinha, processo número 80 de 2025, informando, como eu falei anteriormente, jurisprudência e todas as partes da lei que corroboram minha impugnação.
```

**Estrutura da peça gerada:**
- **Endereçamento** ao órgão e identificação do processo.
- **Legitimidade e tempestividade:** a empresa atua no ramo de comércio de móveis, incluindo cadeiras, e tem interesse em participar do certame.
- **Dos fatos:** o edital tem por objeto a aquisição de cadeiras; exige carta/declaração de autorização do fabricante como condição de participação; "diversos fabricantes trabalham com política comercial restritiva, emitindo tais cartas apenas para um distribuidor ou revenda por licitação"; assim, "apenas uma empresa escolhida pelo fabricante consegue cumprir a exigência editalícia".
- **Do direito:** a Lei 14.133 reforça, no art. 5º, entre outros, os princípios da igualdade, da competitividade e do julgamento objetivo; "uma decisão tipicamente privada do fabricante [...] passa a definir de forma indireta quem poderá ser o vencedor da licitação"; a exigência "restringe indevidamente a competitividade, quebra a isonomia, desvirtua o objeto da licitação" e não está prevista em lei como documento de habilitação; "a fase de habilitação destina-se a comprovar capacidade do licitante para executar o objeto".
- **Da jurisprudência:** acórdãos do TCU que vedam exigir declaração do fabricante como condição de habilitação (ver números na tabela ao final da aula).

> ⚠️ **Observação:** o instrutor cita a NR-17 como norma que, na prática dele, vinha acompanhada da exigência de carta de autorização do fabricante na revenda de cadeiras. A transcrição não detalha a relação entre a norma e a exigência.

#### Prompt 16.2-C — Auditoria de jurisprudência e artigos
**Quando usar:** imediatamente depois de gerar qualquer peça que cite lei e acórdão.

```text
Chat, analise toda a jurisprudência, artigos citados, revise se as informações, como as do TCU, são realmente verdadeiras e rastreáveis. E se tiver mais alguma argumentação para fortificar essa peça, faça.
```

**Resultado observado no vídeo:** o ChatGPT devolveu uma seção de "ajustes de pontos que merecem atenção" e admitiu que, dos acórdãos mencionados no rascunho, **o 423 existia, mas o 486 só tinha sido encontrado em um sumário de decisões, sem confirmação do texto integral**. O instrutor usa exatamente essa falha para mostrar o risco de protocolar sem conferir.

#### Prompt 16.2-D — Refazer só com informação verificável
**Quando usar:** depois da auditoria, para produzir a versão final.

```text
Revise essas informações e agora me dê a impugnação alterada somente com informações verídicas e rastreáveis.
```

> **Atenção:** a IA pode citar acórdão que não existe, citar número errado ou usar decisão antiga. O pregoeiro vai pesquisar. "O chat pega informação muito antiga" — se for o caso, peça expressamente informações mais atuais.

#### O que não é impugnável
Segundo o instrutor, o pregoeiro pode especificar um produto por duas justificativas legítimas:
- **Padronização** — compras recorrentes de um mesmo produto, que o órgão consegue justificar.
- **Necessidade** — exemplo da frota: não há como fazer manutenção de um carro Toyota com peça de outro modelo.

Nesses casos, a impugnação não prospera. O instrutor cita o exemplo do iPhone 16 Pro Max de forma ambígua na transcrição.

> ⚠️ **Observação:** a transcrição registra "óbvio que pra iPhone isso não vai valer", sem deixar claro se o instrutor quis dizer que a padronização do iPhone seria ou não impugnável. O critério que ele enuncia é objetivo: só se impugna exigência que de fato seja restritiva sem justificativa.

> **Dica de ouro:** a impugnação serve tanto para retirar exigência quanto para acrescentar — ver o uso invertido em 16.3-E.

### Números, prazos e valores citados
| Item | Valor | Contexto |
|---|---|---|
| Processo do exemplo | nº 80 de 2025 | Marinha do Brasil, nos dois prompts |
| Item do esclarecimento | lâmpada tubular | Sem potência e sem modelo no edital |
| Resposta hipotética do órgão | T5, 50 W | Suposição do instrutor para explicar o vínculo |
| Artigo citado na impugnação | art. 5º da Lei 14.133 | Igualdade, competitividade e julgamento objetivo |
| Acórdãos do TCU citados | 486/2000 e 423 | A própria IA confirmou o 423 e não confirmou o texto integral do 486 |
| Numeração incerta | "1350" | Aparece na fala da auditoria sem contexto claro |

### Erros e alertas
- Mandar esclarecimento sem órgão, número do processo e item — o mesmo órgão tem vários processos.
- Tratar a resposta da IA como jurisprudência verificada: no próprio vídeo ela admite não ter confirmado um dos acórdãos.
- Protocolar impugnação citando acórdão que o pregoeiro não consegue localizar.
- Impugnar padronização ou necessidade justificada.
- Achar que toda exigência técnica é restritiva — o teste é a justificativa e o efeito sobre a competitividade.

---

## Aula 16.3 — Recursos e Contrarrazões
<!-- fonte: Aula 16.3 -->

**Resumo:** Mostra como conduzir recurso e contrarrazão explicando a situação ao ChatGPT, já que cada peça é específica. No recurso, o caso é um concorrente habilitado com nota fiscal quando o edital exigia atestado de capacidade técnica. Na contrarrazão, o caso é a defesa de quem compra de distribuidor autorizado contra a alegação de que o edital exigiria vínculo direto com o fabricante.

### Por que não há prompt fixo
- Recurso e contrarrazão "são situações diferentes": é preciso explicar o caso e pedir que a IA incremente e aprimore a peça.
- O instrutor recomenda colocar **todos os erros e análises identificados** na descrição, para a IA entender o que se quer e buscar a jurisprudência adequada.
- O que é reaproveitável são os complementos: pedir verificação prévia das leis e jurisprudências e pedir exemplos de peças que já funcionaram.

### Caso de uso 1 — Recurso

**Contexto do instrutor (fictício):** fornecimento de ar-condicionado. O edital exigia atestado de qualificação técnica, mas o concorrente foi habilitado apresentando apenas uma nota fiscal.

**Diferença entre nota fiscal e atestado:**
- A nota fiscal comprova um fornecimento prévio do material.
- O atestado de capacidade técnica informa que o serviço foi prestado conforme o órgão pediu — inclusive que não houve atraso e que a execução foi a contento.
- A nota não cobre o risco de o equipamento ter sido entregue, mas o serviço de instalação ter ficado ruim ou dado problema depois.

| Campo | Detalhe |
|---|---|
| **Objetivo** | Desclassificar concorrente habilitado com nota fiscal em lugar do atestado de capacidade técnica exigido no edital |
| **Ferramenta** | ChatGPT |
| **Entradas necessárias** | Número do processo; órgão; objeto e quantidade; o que o edital exigia; o que o concorrente apresentou; por que o documento é insuficiente |
| **Saída esperada** | Peça de recurso administrativo com identificação, fatos, direito, jurisprudência e pedido |
| **Como validar** | O prompt já exige verificação prévia de leis e jurisprudências; ainda assim, revisar cada citação antes de protocolar |
| **Riscos e limitações** | Janela de 20 minutos para manifestar intenção de recurso; peça jurídica é trabalho de advogado; alucinação de citação |

#### Prompt 16.3-A — Recurso contra habilitação com nota fiscal

```text
Chat, preciso entrar com um recurso no processo número 70 de 2025 da Marinha do Distrito Federal. O processo se trata de aquisição de ar condicionado com instalação 56 mil BTUs e o meu concorrente foi habilitado utilizando uma nota fiscal para comprovar fornecimento quando o edital exige claramente uma comprovação técnica.

Monte uma peça de recurso alegando tudo que for possível para desclassificá-lo e coloque todas as jurisprudências necessárias. Antes de me informar, já verifique cada uma das leis e jurisprudências citadas para não ter risco de você me dar uma informação inexistente.
```

**Estrutura da peça gerada:**
- **Endereçamento:** "Ilustríssimo Senhor Pregoeiro", com identificação do processo, do pregão eletrônico e do objeto (aquisição de ar-condicionado de 56 mil BTUs com instalação).
- **Fatos:** a empresa concorrente foi habilitada apenas com nota fiscal; o edital exigia atestado de capacidade técnica; a nota não demonstra que o equipamento tinha a mesma capacidade, que houve serviço de instalação associado, que a execução foi a contento, nem é documento previsto no rol de habilitação técnica.
- **Direito:** a Lei 14.133 estabelece os princípios da vinculação ao edital, da isonomia, do julgamento objetivo, da legalidade e da competitividade; "o edital é, portanto, lei interna do certame"; aceitar a nota fiscal isolada "alterou unilateralmente a regra de habilitação prevista no edital".
- **Jurisprudência:** o TCU já assentou que alterar os documentos de habilitação fora do rol do edital viola a vinculação ao instrumento convocatório.
- **Art. 67:** a qualificação técnica é restrita, entre outros, a profissional registrado, certidões ou atestados; a nota fiscal não consta do artigo nem de outro dispositivo como documento hábil, por si só, a comprovar qualificação técnica.
- **Nota fiscal é complementar:** "pode, no máximo, complementar um atestado em diligência".

#### Prompt 16.3-B — Refino jurídico da peça
**Quando usar:** depois de gerar o recurso, para melhorar organização e linguagem.

```text
Transforme em uma peça com um desenvolvimento mais claro, argumentação mais sólida e linguagem jurídica para nos favorecer.
```

**O que o refino muda, segundo o instrutor:** a peça passa a ter síntese objetiva, enquadramento jurídico e da ilegalidade, violação direta ao edital e ao princípio da vinculação, e o argumento de que "nota fiscal não é documento de habilitação técnica". Fica "muito mais visualmente" organizada.

> **Dica de ouro:** "Quem faz recurso é advogado." A IA ajuda, mas a peça tem de ter linguagem jurídica — e situações específicas exigem acompanhamento profissional. O instrutor cita Ana Clara Rocha, advogada que terá módulo sobre sanções no treinamento.

> **Atenção:** "Já ganhei muito recurso assim, mas também já perdi alguns" — a recomendação é ter a ajuda de um profissional.

> **Atenção:** depois da habilitação/aceitação, o prazo para **manifestação de intenção de recurso é de somente 20 minutos**. É preciso acompanhar a sessão ao vivo para não perder a janela.

### Caso de uso 2 — Contrarrazão

**Contexto do instrutor (fictício):** o edital pede carta de credenciamento ou vínculo com o fabricante. O concorrente recorre alegando que esse vínculo teria de ser **direto**. A empresa recorrida compra de distribuidor autorizado — participa da cadeia de fornecimento, mas não diretamente do fabricante.

| Campo | Detalhe |
|---|---|
| **Objetivo** | Defender a própria habilitação, demonstrando que o edital não exige vínculo direto e que o distribuidor autorizado integra a cadeia formal de fornecimento |
| **Ferramenta** | ChatGPT |
| **Entradas necessárias** | O que o concorrente alega; como a empresa se abastece; o texto exato da exigência do edital; número do processo e identificação das partes |
| **Saída esperada** | Contrarrazão com síntese da alegação, interpretação da exigência, jurisprudência e pedido de improcedência |
| **Como validar** | Conferir no edital se não há mesmo a palavra "direto" ou equivalente; checar os acórdãos; comparar com os modelos de peças que funcionaram (16.3-D) |
| **Riscos e limitações** | Cada caso é específico; a IA pode ampliar o alcance da jurisprudência; a tese depende do texto exato do edital |

#### Prompt 16.3-C — Contrarrazão pela cadeia de fornecimento

```text
Chat, preciso fazer uma contrarrazão, pois fui habilitado em um processo que pede vínculo com o fabricante, mas não necessariamente vínculo direto. Resumindo, meu concorrente alega que preciso ser vinculado diretamente no fabricante, sendo que eu compro de distribuidor autorizado. Ou seja, faço parte da cadeia de fornecimento, porém não diretamente.

Monte uma contrarrazão com jurisprudência para me defender.
```

**Estrutura e argumentos da peça gerada:**
- **Síntese da alegação da recorrente:** a habilitação seria irregular porque o edital exigiria vínculo com o fabricante, e esse vínculo teria de ser exclusivamente direto.
- **Interpretação correta da exigência:** o edital não exige vínculo direto; exige vínculo, "o que juridicamente e operacionalmente abrange toda a cadeia formal de fornecimento, incluindo distribuidores autorizados".
- **Argumento de texto:** se o edital quisesse restringir ao vínculo direto, teria usado expressões como "revendedor direto do fabricante", "representante exclusivo", "parceiro homologado oficialmente pelo fabricante" ou "certificado expedido exclusivamente pelo fabricante".
- **Princípio aplicável:** interpretação restritiva das exigências de habilitação — o TCU é categórico: as exigências "devem ser interpretadas restritivamente, não podendo ser ampliadas pelo intérprete".
- **Cadeia de fornecimento:** indústria produtora → distribuidores → revendedores → cliente final.
- **Conclusão:** "é válida a comprovação de relação comercial por meio de distribuidor autorizado"; é "irregular a exigência de representante exclusivo quando basta comprovar que o produto provém de cadeia regular de fornecimento"; "exigências excessivas de habilitação comprometem a competitividade e devem ser afastadas"; pedido de improcedência.

#### Prompt 16.3-D — Buscar contrarrazões que já funcionaram
**Quando usar:** para checar se a linha de argumentação já foi aceita por pregoeiro e ganhar modelos de redação.

```text
Me dê contrarrazões parecidas que já foram utilizadas e tiveram sucesso.
```

**Resultado observado:** o ChatGPT devolveu modelos, entre eles:
- **Modelo 1 — acolhido pelo pregoeiro:** "Cumpre ressaltar que o edital não exige vínculo direto com o fabricante, mas apenas que o fornecedor comprove a origem regular do produto."
- **Modelo 2 — vencedor:** "A interpretação sugerida pela recorrente reduz indevidamente a competitividade do certame, restringindo o número de potenciais fornecedores sem justificativa técnica."

> **Dica:** pedir exemplos de peças já aceitas serve para verificar se a linha de argumentação está correta antes de protocolar.

### Uso invertido da impugnação — acrescentar exigências
O instrutor mostra que a impugnação também pode ser usada para **adicionar** restrições, e não só para retirá-las.

#### Prompt 16.3-E — Impugnação para restringir a concorrência
**Contexto de uso:** produto que o licitante quer muito ganhar; o edital é colocado no chat e a IA levanta possibilidades de impugnação para incluir exigências restritivas.

```text
Chat, veja todas as possibilidades de impugnação para que a gente adicione exigências restritivas naquele edital.
```

Segundo o instrutor, o efeito buscado é "reduzir a sua concorrência" e "ter mais margem de lucro".

> ⚠️ **Observação:** o curso apresenta a tática sem discutir limites legais, risco de a impugnação ser julgada improcedente ou contradição com os princípios de isonomia e competitividade invocados na própria Aula 16.2. O documento registra o conteúdo do curso, não uma recomendação.

### Números, prazos e valores citados
| Item | Valor | Contexto |
|---|---|---|
| Processo do recurso | nº 70 de 2025 | Marinha do Distrito Federal |
| Objeto do recurso | ar-condicionado com instalação, 56 mil BTUs | Caso fictício |
| Janela de intenção de recurso | 20 minutos | Após a habilitação/aceitação do concorrente |
| Artigo citado | art. 67 da Lei 14.133 | Qualificação técnica: profissional registrado, certidões ou atestados |
| Princípios citados | vinculação ao edital, isonomia, julgamento objetivo, legalidade, competitividade | Lei 14.133 |
| Extensão de prazo obtida pelo instrutor (fora do caso) | mais de 90 dias | Relatada na Aula 16.6 |

### Erros e alertas
- Perder os 20 minutos da manifestação de intenção de recurso por não acompanhar a sessão.
- Protocolar recurso sem verificar as jurisprudências que a IA citou.
- Usar nota fiscal como se fosse atestado de capacidade técnica — ou aceitar que o concorrente o faça sem recorrer.
- Afirmar que o edital exige vínculo direto sem conferir o texto exato.
- Tratar contrarrazão genérica como se servisse para qualquer caso: cada situação tem argumento próprio.
- Abrir mão do advogado em peça de maior complexidade.

---

## Aula 16.4 — Fornecedores com IA
<!-- fonte: Aula 16.4 -->

**Resumo:** Ensina dois fluxos de garimpagem de fornecedores com ChatGPT: um por preço, cobertura e contato, e outro restrito a fornecedores e marcas com histórico comprovado em licitações. O instrutor testa ao vivo com lâmpadas e cabo HDMI, mostra como iterar até o prompt ficar bom e como validar a confiabilidade dos sites.

**Antes da IA:** o instrutor dependia de softwares com histórico de compras e listas de fornecedores. Hoje, segundo ele, a IA "está muito atualizada" e consegue recuperar processos antigos.

### Caso de uso 1 — Fornecedores por preço e cobertura

| Campo | Detalhe |
|---|---|
| **Objetivo** | Encontrar os fornecedores mais baratos que atendam aos requisitos mínimos do edital, dando preferência a marcas já vistas em licitações, com sites e contatos |
| **Ferramenta** | ChatGPT |
| **Entradas necessárias** | Item (ex.: lâmpada bulbo 15 W); requisitos mínimos do edital; depois, os ajustes pedidos a cada rodada |
| **Saída esperada** | Marcas mais usadas + no mínimo 10 fornecedores, separados por categoria (fabricante, representante, lojista, atacadista, distribuidor), com links, sites, WhatsApp, Instagram e telefone |
| **Como validar** | Reconhecer as marcas conhecidas do nicho; cobrar os fornecedores que faltaram; cruzar com a própria experiência; testar o contato |
| **Riscos e limitações** | A IA não entrega tudo de uma vez; fornecedores desconhecidos ou sem site ativo; sites clonados e golpes |

#### Prompt 16.4-A — Meta-prompt para encontrar fornecedores

```text
Fala, chat! Eu sou um analista de licitação. Portanto, meu objetivo é criar um prompt para encontrar os fornecedores mais baratos e que atendem aos requisitos mínimos de um edital. Dê preferência a marcas que você já viu sendo utilizada em alguma licitação.

Faça o prompt para eu aplicar no nicho que quiser. Me dê, além dos melhores e mais baratos fornecedores, os sites e contatos para que eu possa agilizar o processo.
```

#### Prompt 16.4-B — Prompt gerado pela IA (primeira versão)
**Status:** a leitura foi interrompida no vídeo; o texto abaixo é o trecho inteligível.
**Aplicação no vídeo:** item "lâmpadas, bulbo, 15 watts".

```text
Você é um consultor especializado em achar fornecedores baratos e confiáveis para licitações públicas.

Seu objetivo é encontrar as marcas mais utilizadas e aceitas em licitações para o item abaixo, os fornecedores mais baratos, empresas que entregam para todo o Brasil, links diretos, sites, WhatsApp, Instagram, telefone, separar os fornecedores por categoria, se são fabricantes, representantes, lojistas, atacadistas, distribuidores, e trazer, no mínimo, 10 opções. Crie uma tabela [...]
```

**Resultado observado:** a IA devolveu as marcas Elgin, Taschibra e Ourolux e os fornecedores Ultraluz Atacado, Planet Iluminações e Distribuidora Martins. O instrutor considerou poucos fornecedores e notou que faltavam os melhores.

#### Prompt 16.4-C — Cobrar a lista completa
**Quando usar:** sempre que a saída vier incompleta.

```text
Você me deu alguns fornecedores desconhecidos e os melhores você não me deu todos. Melhore esse prompt e me dê uma lista com ao menos 10.
```

**Resultado observado:** apareceram Gelight, Savanti, Cia do LED, LED Planet, Ultra Luz, Sinus LED, Atacado Online e Bora LED, com o instrutor validando ou descartando cada um pela experiência própria.

#### Prompt 16.4-D — Pedir contatos dos representantes
**Quando usar:** depois de fechar a lista de marcas, para encurtar o caminho até o orçamento.

```text
Quero agora os contatos dos representantes diretos das marcas.
```

**Resultado observado:** telefone da Elgin para perguntar sobre revenda e representante de licitação; e-mail da Ourolux e da Avante para revendedores e distribuidores. O instrutor destaca que a IA entregou os contatos apenas das primeiras marcas.

> **Dica:** ao ligar para a marca, peça o contato do representante da sua região — normalmente perguntam a região (DF, Goiás, Minas Gerais etc.).

#### Prompt 16.4-E — Cobrar os contatos que faltaram

```text
Cadê os contatos dos outros fornecedores?
```

**Resultado observado:** a IA completou Ultralux, LED e Sinus LED com site, marca, telefone e e-mail.

#### Prompt 16.4-F — Congelar o formato que funcionou
**Quando usar:** quando a última resposta ficou organizada do jeito desejado.

```text
Gostei do resultado dessa última busca. Me dê um prompt que faça com que toda vez que eu for procurar, o resultado seja disposto dessa forma.
```

#### Prompt 16.4-G — Prompt de formato blocado gerado pela IA
**Status:** trecho final não inteligível na transcrição.

```text
Você agora é um consultor. O formato obrigatório da resposta é: liste primeiro as marcas oficiais pertinentes ao item, depois liste no mínimo 10 fornecedores reais do item solicitado. A resposta deve sempre vir organizada em blocos, não trazer fornecedores desconhecidos, sem site ativo, sem CNPJ ou sem contato, priorizar marcas e fornecedores conhecidos no mercado, especialmente os já utilizados em licitação. A resposta deve ser objetiva, clara e sem [trecho não inteligível na transcrição].
```

**Aplicação no vídeo:** item "cabo HDMI 3 metros".

**Resultado observado:** Elgin, Pix, Loja Elétrica.com, Vinic, Mark & Rank, Central Cabos, Odesso Distribuidora, Loja Elétrica, Mundo Ar, Mirão, CJ Cabo Distribuidora, Portline, Cirilo Cabos, House Eletrônica e Nova Conexão Cabos.

> **Dica de ouro:** "O chat nem sempre vai estar 100% alinhado com o que você quer. Vai conversando com ele. Se faltar alguma informação, vai adaptando, vai pedindo para ele melhorar aquele prompt até você chegar no prompt perfeito."

#### Marcas e fornecedores citados na aula
| Item | Marcas citadas pela IA | Validação do instrutor |
|---|---|---|
| Lâmpada bulbo 15 W | Elgin, Taschibra, Ourolux | Elgin, Ourolux e Avanti têm preços ótimos; marcas mais vendidas em licitação, segundo ele: Ultraluz, Super LED, G-Lite, Elgin, Ourolux e Avanti |
| Cabo HDMI 3 m | Elgin, Pix, Loja Elétrica.com, Vinic, Mark & Rank, Central Cabos, Odesso, Mundo Ar, Mirão, CJ Cabo, Portline, Cirilo Cabos, House Eletrônica, Nova Conexão Cabos | Elgin "vende muita coisa" (lâmpada, cabo); Mirão é recomendado |

> ⚠️ **Observação:** nomes de marcas foram normalizados apenas quando o erro de reconhecimento de voz era inequívoco ("Eugene" e "Eguinho" → Elgin; "Tachibra"/"Trashibra" → Taschibra; "Ouro Lux"/"Auralux" → Ourolux). Grafias incertas foram mantidas como transcritas ("Avanti"/"Avante"/"Avalanche", "Gelight"/"G-Lite", "Savanti").

### Caso de uso 2 — Fornecedores e marcas validados em licitações

| Campo | Detalhe |
|---|---|
| **Objetivo** | Encontrar apenas fornecedores que já disputaram licitações, com link do processo, valores e situação, e descobrir quais marcas eles usaram |
| **Ferramenta** | ChatGPT |
| **Entradas necessárias** | Item, com a descrição mais específica possível (ex.: lâmpada tubular T5) |
| **Saída esperada** | Blocos por fornecedor, com razão social, CNPJ, item, valor ofertado/adjudicado, órgão, modalidade, ano, link e observações; depois, marcas usadas |
| **Como validar** | Abrir o link do processo, baixar os documentos do fornecedor, conferir a marca utilizada; checar Reclame Aqui e tempo de empresa |
| **Riscos e limitações** | Link inexistente ou desatualizado; CNPJ e valores precisam de conferência; o prompt completo pede no mínimo 5 fornecedores, embora o instrutor peça 10 |

#### Prompt 16.4-H — Fornecedores citados em licitações (íntegra da descrição da aula)
**Quando usar:** quando se quer fornecedor já validado pelo mercado público, e não apenas o mais barato.

```text
Você agora é um analista especializado em garimpar fornecedores que já foram citados em licitações.

Sempre que eu informar um item, você deve me retornar APENAS fornecedores que:

Já apareceram em licitações (pregão, dispensa, SRP ou concorrência).

Já apresentaram propostas, lances, preços registrados ou foram adjudicados.

Tenham dados que possam ser rastreados.

Para cada fornecedor encontrado, você DEVE trazer:

Nome da empresa (razão social)

CNPJ (se disponível)

Link da licitação onde foi citado (DOU, PNCP, ComprasNet, BLL, Licitanet etc.)

Modalidade (pregão, dispensa, SRP, concorrência etc.)

Órgão comprador

Ano da licitação

Item semelhante ao solicitado

Valor proposto / valor adjudicado / preço registrado

Situação (vencedor, desclassificado, participante, registrado etc.)

FORMATO OBRIGATÓRIO DA RESPOSTA:

Fornecedor:
CNPJ:
Item citado:
Valor ofertado / adjudicado:
Órgão:
Modalidade:
Ano:
Link da licitação:
Observações:

(Repita o bloco para no mínimo 5 fornecedores diferentes.)

Item para pesquisa:
[COLE AQUI O ITEM — ex.: lâmpada LED bulbo 15W, cabo HDMI 3 metros, cadeira universitária etc.]
```

> ⚠️ **Observação:** o prompt pede no mínimo 5 fornecedores, mas o instrutor aplica pedindo 10 e depois cobra "ao menos 10 processos". A divergência está no material original.

**Aplicação no vídeo:** item "lâmpada tubular T5".

**Resultado observado:** fornecedor RC Teive Comércio e Distribuição, valor ofertado R$ 59.000. O instrutor mostra que é possível clicar no link, abrir o processo, baixar os documentos do fornecedor e descobrir a marca utilizada.

#### Prompt 16.4-I — Descobrir as marcas usadas pelos fornecedores

```text
Quero que você me cite quais marcas foram utilizadas por esses fornecedores. Me dê sempre ao menos 10 processos.
```

**Resultado observado:** marcas Osram, Taschibra, Decorlux e Impalux.

> **Dica de ouro:** este é o fluxo mais assertivo, segundo o instrutor: "uma marca que já é utilizada para venda governamental é uma marca validada".

#### Prompt 16.4-J — Verificar se os sites são confiáveis

```text
Verifique se os sites são confiáveis, nota no Reclame Aqui, e também quanto tempo de empresa.
```

**Resultado observado:** uma marca classificada como "boa" no Reclame Aqui, com mais de 70 anos de empresa e tempo médio de resposta de 19 a 20 dias; outra com nota maior e tempo de empresa não localizado com facilidade.

> **Atenção:** o instrutor relata tentativas de golpe: sites clonados, fornecedores com preço estranho na hora da compra. Sempre conferir Reclame Aqui, tempo de empresa e existência real do site.

### Dicas de fornecedor
- **O governo nem sempre quer a melhor qualidade.** "Fornecedor de licitação nem sempre vai ser a melhor qualidade. Às vezes eles só querem um item que atenda o que eles precisam e seja o mais barato."
- Não se apegue ao fornecedor antigo nem à melhor marca: o critério é atender a especificação com preço competitivo.
- Fornecedor já citado em licitação reduz o risco de golpe, porque passou pelo crivo de um processo público.
- Use os processos para descobrir nicho novo: "você pega a documentação de fornecedor, você descobre nicho novo".

### Números, prazos e valores citados
| Item | Valor | Contexto |
|---|---|---|
| Mínimo de fornecedores pedido na conversa | 10 | "ao menos 10" |
| Mínimo no prompt completo | 5 | Bloco "repita para no mínimo 5 fornecedores" |
| Item de lâmpada | bulbo 15 W | Primeiro teste |
| Item de cabo | HDMI 3 metros | Segundo teste |
| Item de lâmpada | tubular T5 | Teste do fluxo de licitações |
| Valor ofertado | R$ 59.000 | Fornecedor RC Teive |
| Tempo de empresa | mais de 70 anos | Marca avaliada no Reclame Aqui |
| Tempo médio de resposta | 19 a 20 dias | Reclame Aqui da mesma marca |

### Erros e alertas
- Aceitar a primeira lista como definitiva — a IA entrega parte e completa sob cobrança.
- Comprar de site sem conferir Reclame Aqui, tempo de empresa e sinais de clone.
- Escolher pelo preço sem verificar se o fornecedor entrega em todo o Brasil.
- Confundir o prompt completo (mínimo 5) com a instrução do instrutor (10) e achar que a saída está incompleta.
- Achar que a IA "inventou" um fornecedor sem abrir o link do processo para conferir.

---

## Aula 16.5 — Análise de Edital com IA
<!-- fonte: Aula 16.5 -->

**Resumo:** Ensina a criar um prompt de análise de edital com estrutura visual fixa, aplica em dois editais reais baixados do PNCP e mostra como lidar com informação ausente, PDF sem texto e troca de edital no mesmo chat. Fecha com um prompt para listar documentos e gerar modelos de declaração.

**Ganho declarado:** "Antigamente metade do meu dia era só de análise de edital. Hoje em dia, em poucos minutos, eu foco ali, faço as análises e coloco tudo bem escrito de uma forma visualmente acessível."

### Caso de uso — Análise de edital

| Campo | Detalhe |
|---|---|
| **Objetivo** | Analisar o edital de forma rápida, objetiva e sem perder informação, com prazos, forma de pagamento, habilitação, riscos e pontos estratégicos |
| **Ferramenta** | ChatGPT, com o PDF do edital anexado |
| **Entradas necessárias** | PDF com texto selecionável; o prompt completo; e, se houver, informações adicionais que o prompt não previu |
| **Saída esperada** | Relatório em seções fixas, com identificação, objeto, prazos críticos, entrega, pagamento, habilitação por categoria, riscos, tabela de itens, regime de execução e pontos estratégicos |
| **Como validar** | Conferir os campos "Não informado no edital"; conferir a fonte/página indicada; comparar com o PDF; ligar para o órgão quando faltar dado |
| **Riscos e limitações** | PDF escaneado como imagem não é analisado; mistura de editais no mesmo chat; informação ausente; a IA pode preencher lacunas se as regras não forem rígidas |

#### Prompt 16.5-A — Meta-prompt para criar a análise

```text
Chat, sou analista de licitação e gostaria de criar um prompt para que eu possa analisar editais de forma rápida, objetiva, sem perder nenhuma informação importante, me dando prazos, forma de pagamento e etc.

Quero que disponibilize esse prompt com elementos visuais para facilitar a identificação de cada parte do processo.
```

> **Dica:** o instrutor destaca que não precisa explicar o "etc.": "O chat vai saber o etc, ele já sabe que a gente está falando de licitação."

#### Prompt 16.5-B — Análise de edital (íntegra da descrição da aula)
**Quando usar:** sempre, antes de decidir participar. A estrutura não deve ser alterada.

```text
Quero que você atue como meu Analista de Licitação Sênior.
Vou enviar um edital e você deverá analisar de forma extremamente objetiva, completa e sem perder nada.

Use a estrutura visual abaixo (NÃO remover, NÃO alterar):

IDENTIFICAÇÃO DO EDITAL

Modalidade:

Número:

UASG / Órgão:

Tipo de disputa (menor preço, maior desconto etc.):

Sistema (Comprasnet, BLL, Banco do Brasil, etc.):

OBJETO RESUMIDO

Descreva o objeto em 2-3 linhas, sem interpretar: apenas o que está escrito.

PRAZOS CRÍTICOS

Data e hora da sessão:

Prazo de entrega (informar com 100% de certeza e mencionar a fonte dentro do edital):

Prazo de garantia (se houver):

Validade da proposta:

Validade da ATA (se for SRP):

ENTREGA DO OBJETO

Endereço completo de entrega:

Forma de entrega (integral / parcelada):

Se houver entregas por lote, listar cada lote com prazos e locais.

Quem recebe (setor responsável):

FORMA DE PAGAMENTO

Prazo de pagamento:

Condições/risco (em caso de silêncio do edital, indicar regra da Lei 8.666/93 ou 14.133/21, conforme aplicável):

Exigência de boletos/notas específicas:

EXIGÊNCIAS DE HABILITAÇÃO
(Separar por categoria visual obrigatoriamente)

Jurídica:

Fiscal:

Trabalhista:

Técnica:

Econômico-financeira:

Declarações obrigatórias:

Documentações complementares importantes:

RISCOS E ALERTAS PARA O LICITANTE

Pontos críticos do edital:

Erros do edital (se houver):

Itens que geram desclassificação:

Exigências que fogem do padrão:

Riscos para MEI / ME / EPP:

ESPECIFICAÇÕES DO OBJETO (por item ou lote)

Tabela clara com: item, descrição resumida, quantidades, observações técnicas.

REGIME DE EXECUÇÃO / MODELO DA COMPRA

Pregão / Dispensa / SRP etc.

Tipo de disputa e regras de lance:

Critérios de desempate:

PONTOS ESTRATÉGICOS

Se for vantajoso participar: sim / não e justificativa técnica.

O que preparar antes da sessão:

O que conferir na planilha de precificação:

REGRAS RÍGIDAS PARA SUA ANÁLISE:

NÃO pode inventar nada.

Se o edital for confuso, você deve avisar.

Se alguma informação não existir, escreva: “Não informado no edital.”

Sempre apresente respostas claras, numeradas e visuais.

Nunca misture seções nem altere a estrutura visual.

Sempre indicar a página ou capítulo de onde a informação foi extraída (se o usuário fornecer o PDF).

Quando eu enviar o edital, responda exatamente neste formato, sem alterar nada.
```

**Acréscimo ditado ao anexar o PDF:** "Se tiverem informações que não foram citadas no prompt, fique à vontade para descrevê-las." O instrutor explica: se a IA vir algo importante que o prompt não previu, deve informar mesmo assim.

#### Prompt 16.5-C — Reiniciar a análise para um novo edital
**Quando usar:** sempre que anexar um segundo edital no mesmo chat.

```text
Chat, essa é uma nova análise. Esqueça as informações anteriores e reaplique o mesmo prompt, com cuidado para não misturar as informações.
```

> **Atenção:** o instrutor relata risco real de a IA confundir os editais quando outro documento é anexado no mesmo chat.

#### Prompt 16.5-D — Documentos e modelos de declaração
**Quando usar:** depois da análise, para montar o checklist de habilitação.

```text
Chat, já me informa todas as documentações que vou precisar enviar. Se houverem declarações além do sistema, me forneça um modelo pronto pra copiar e colar.
```

**Por que pedir os modelos:** alguns sistemas já trazem as declarações para marcar "sim" ou "não" no cadastro da proposta, mas há declarações exigidas no edital que não vêm prontas. A IA entrega o modelo para copiar, colar e assinar.

**Resultado observado:** checklist de documentos prováveis, lista padrão de habilitação e modelos prontos, entre eles:
- declaração de inexistência de fato impeditivo;
- declaração de enquadramento (por exemplo, MEI);
- declarações de integridade e anticorrupção.

### Técnicas operacionais
1. **PDF precisa ter texto selecionável.** Antes de anexar, clique com o mouse e veja se a palavra fica azul. Se o edital for foto de scanner, a IA não consegue analisar; nesse caso, a análise é manual.
2. **Sempre reinicie o contexto** ao trocar de edital (16.5-C).
3. **Diga o que o prompt não previu:** "fique à vontade para descrever".
4. **Informação faltante não é problema:** o prompt manda escrever "Não informado no edital". Depois, "não achou informação? Ligação informal": peça para falar com o setor de licitações e contratos ou com o pregoeiro responsável.
5. **Controle no Trello:** copiar a descrição do processo, o link, o custo, a data e a classificação da margem (boa, média, ruim) nos comentários do cartão. O instrutor diz participar de 5 a 7 editais no mesmo dia.
6. **Certidões:** o próprio ChatGPT orienta em quais sites emitir cada certidão.
7. **MEI:** fica dispensado de prova de inscrição nos cadastros estaduais e municipais; nesse caso, apresentar declaração de que é MEI e está isento.
8. **Balanço de abertura conta como um dos dois últimos exercícios.** Exemplo do instrutor: empresa aberta em 2023, com um ano de atividade em 2024 → os dois últimos exercícios são o balanço de abertura de 2023 e o balanço de 2024.
9. **Papel timbrado e assinatura:** usar um Word com a logo da empresa, substituir nome, CNPJ e endereço, e assinar com certificado A1.

### Editais analisados no vídeo
| Edital | Órgão | Objeto | O que a análise entregou | O que ficou em aberto |
|---|---|---|---|---|
| Dispensa eletrônica nº 7, processo 2025-21 | Conselho Regional de Medicina | Serviço de agente de integração de estágios | Modalidade, sistema Compras.gov, julgamento por menor preço, objeto resumido, habilitação, riscos | Data e hora da disputa, prazo de execução, se a prestação é só no endereço informado ou remota |
| Pregão eletrônico nº 153/2025 | Polícia Militar de Santa Catarina | Aquisição de guinchos elétricos, mínimo 12 mil LB | Objeto detalhado, garantia, validade da proposta, pagamento em 30 dias, habilitação (balanço, certidão negativa de insolvência/falência, regularidade fazendária, isenção por declaração) | Endereço específico de entrega |

> ⚠️ **Observação:** a transcrição oscila nos números dos dois processos: o primeiro é citado como "contratação direta número 7, processo 2025-21" e depois como "contratação direta número 6 de 2025"; o segundo é citado como "pregão eletrônico número 153 de 2025" e depois como "150 de 2025". Prevaleceram os primeiros números, mas o material original é inconsistente.

> ⚠️ **Observação:** a transcrição registra "agente de integração de estádios"; pelo contexto do serviço contratado, o termo provável é "estágios".

### Números, prazos e valores citados
| Item | Valor | Contexto |
|---|---|---|
| Processo 1 | Dispensa eletrônica nº 7 / 2025-21 | Conselho Regional de Medicina |
| Processo 2 | Pregão eletrônico nº 153/2025 | Polícia Militar de Santa Catarina |
| Capacidade de tração | mínimo 12 mil LB | Guincho elétrico |
| Pagamento | 30 dias | Exemplo do edital da PMSC |
| Balanços exigidos | últimos dois exercícios | Balanço de abertura conta como um |
| Editais por dia | 5 a 7 | Rotina do instrutor no Trello |
| Tempo de análise | de metade do dia para poucos minutos | Comparação antes/depois da IA |

### Erros e alertas
- Anexar PDF escaneado como imagem e concluir que "a IA não funciona".
- Analisar dois editais no mesmo chat sem reiniciar o contexto.
- Aceitar "Não informado" sem conferir no PDF e sem ligar para o órgão.
- Deixar de conferir a página/fonte indicada pela IA.
- Esquecer declaração que não vem pronta no sistema.
- Usar declaração sem papel timbrado ou sem assinatura.
- Contar o balanço de abertura como se não valesse exercício.

---

## Aula 16.6 — Dilações de Prazo com IA
<!-- fonte: Aula 16.6 -->

**Resumo:** Explica o que é dilação de prazo e ensina a montar o pedido com ChatGPT: primeiro o prompt, depois a situação fática, depois a fundamentação jurídica e, por fim, a lista de documentos que tornam o pedido difícil de recusar. O caso condutor é o caminhão da transportadora que quebrou.

**O que é dilação:** quando há prazo pré-estabelecido para entregar produto ou serviço ao governo, é possível pedir mais prazo, com base na lei, desde que haja justificativa que o órgão aceite.

**Premissa do instrutor:** "A administração pública sempre tem o interesse de fazer com que você fornecedor consiga realizar a entrega e que você não tome prejuízo. Ninguém aqui quer prejudicar ninguém." Ainda assim, sem argumentação, o pedido pode ser recusado.

### Caso de uso — Pedido de dilação de prazo

| Campo | Detalhe |
|---|---|
| **Objetivo** | Obter extensão do prazo de entrega, com fundamentação e prova de fato alheio à vontade do fornecedor |
| **Ferramenta** | ChatGPT (versão paga, segundo o instrutor) para redigir; envio por e-mail ou ofício ao órgão |
| **Entradas necessárias** | Número do processo; órgão; data final; data do ocorrido; causa; data desejada; provas do fato |
| **Saída esperada** | Peça com objetivo, justificativa, fundamentação legal e jurisprudencial, pedido de data específica e fecho; mais a lista de documentos de suporte |
| **Como validar** | Conferir datas e causa; conferir art. 111 e jurisprudência citada; anexar prova coerente; pedir data com folga |
| **Riscos e limitações** | Recusa por falta de argumento; alegação de negligência; pedido genérico sem data; prova fraca; pedido em cima do prazo |

#### Prompt 16.6-A — Meta-prompt para a dilação

```text
Chat, me ajuda a criar um prompt para solicitar uma dilação de prazo. Depois que chegarmos em um prompt perfeito, vou te explicar a minha situação para que você monte a dilação completa.
```

> **Dica:** o instrutor destaca que não precisou dizer que era licitação: "o chat é tão inteligente que ele já saca o que você está precisando".

#### Prompt 16.6-B — Prompt base gerado pela IA
**Status:** lido em voz alta e truncado na transcrição; o texto abaixo é a reconstrução do trecho inteligível.

```text
[...] vem por meio desta solicitar, de forma fundamentada, a dilação de prazo referente ao procedimento [número do processo] [...]. Destaque que a prorrogação é necessária para garantir plena conformidade com as exigências. Solicito, portanto, a extensão de prazo.
```

**Limite observado:** o prompt ainda não tinha a parte argumentativa da motivação.

#### Prompt 16.6-C — Exigir jurisprudência e motivação

```text
Preciso de jurisprudência e no prompt deve ter a parte argumentativa da motivação pela qual estamos solicitando essa dilação.
```

**Resultado observado:** o prompt passou a prever justificativa por risco de descumprimento, caráter externo do fato e ausência de negligência, além de fundamentação jurídica com entendimento do TCU e artigo 111 da Lei 14.133.

> **Dica de ouro:** "A gente tem que mostrar pro órgão que não é culpa nossa. Foi um acaso, um fator externo que ocasionou aquela necessidade." Isso demonstra transparência e aumenta a chance de aceite.

> **Dica:** se você já sabe que vai atrasar, avise o órgão antes de pedir a dilação — o aceite fica mais fácil.

#### Prompt 16.6-D — Inserir a situação fática e a data
**Quando usar:** depois de o prompt base estar pronto. No vídeo, os dados foram informados em etapas; o texto abaixo consolida a entrada.
**Observação:** o instrutor digitou um número fictício de dispensa eletrônica (90.010/90.020) apenas para simular.

```text
O processo é a dispensa eletrônica nº [número]. A motivação é que o caminhão quebrou e, infelizmente, é um fator superveniente, ou seja, está fora dos nossos controles. A gente já está em cima do prazo: a data final é dia 17 e me informaram o ocorrido dia 16. Explique que não foi negligência e que foi um fator fora do nosso controle. Deixe a dilação pronta para copiar e colar. O órgão é a Marinha do Brasil.
```

**Resultado observado:** a peça foi gerada com objetivo, justificativa, fundamentação técnica e jurisprudencial e pedido de prorrogação para data específica.

> **Dica de ouro:** peça sempre um prazo um pouco maior do que o necessário. Se o prazo real é dia 17, peça até dia 19 ou 20, para absorver imprevistos.

#### Prompt 16.6-E — Documentos para tornar o pedido difícil de recusar

```text
Chat, quais documentos eu poderia enviar para que minha dilação de prazo fosse praticamente impossível de ser negada?
```

### Estrutura da peça gerada
- **Endereçamento** ao órgão.
- **Objetivo:** assegurar o cumprimento integral das exigências, preservar o interesse público e a continuidade do fornecimento dentro dos padrões de eficiência.
- **Justificativa:** fato superveniente, fora do controle da empresa, sem negligência.
- **Fundamentação:** o TCU reconhece que a prorrogação pode ser admitida quando houver motivação formalmente justificada; o art. 111 da Lei 14.133 permite a prorrogação quando houver impedimento decorrente de fatos não atribuíveis ao contratado.
- **Pedido com data:** "Diante do exposto, solicito a prorrogação do prazo de entrega para a data de X ou para outra que a administração possa considerar adequada."
- **Fecho:** "Considere-me à disposição para quaisquer esclarecimentos adicionais."

> ⚠️ **Observação:** a transcrição registra "a adequação atemporal visa resguardar o correto cumprimento do objeto"; o termo provável é "a prorrogação temporal".

### Provas de suporte
| Documento | O que comprova | Comentário do instrutor |
|---|---|---|
| Ofício da transportadora | Assume a culpa, com data e hora do ocorrido | "Se você conseguir um ofício da transportadora assumindo aquela culpa [...] isso já vai servir" |
| E-mail da tratativa | Formaliza a comunicação e a responsabilidade | "Deixa pro órgão muito mais sério, muito mais válido" do que print |
| Print de conversa (WhatsApp) | Versão mais simples da comunicação | "Você consegue justificar com um printzinho? Consegue" |
| Ordem de serviço da oficina | Data e hora de entrada do caminhão, descrição da falha mecânica, assinatura ou carimbo da oficina, previsão de conclusão do reparo | Documento "com um pouco mais de robustez"; nem sempre pedido |
| Nota fiscal ou pré-orçamento | Dimensiona o serviço/reparo | Idem |
| Fotos e vídeos do caminhão quebrado | Comprovam o fato material | Idem |
| Comprovante do [termo não inteligível na transcrição] | Comprova o deslocamento/reboque | Idem |
| Comunicação interna imediata (WhatsApp, e-mail, SEI) | Mostra que a empresa agiu rápido | Idem |
| Relatório interno de ocorrência | Registra formalmente o incidente | Idem |
| Comprovação de manutenção em dia | Afasta a tese de negligência | Idem |

> **Atenção:** o instrutor classifica esses documentos como "muito difíceis de ser pedidos". O ofício da transportadora, sozinho, já tende a ser suficiente para o aceite.

### Prazos
- **Ideal:** pedir a dilação até **3 dias antes** do prazo final.
- **Se o problema estourar em cima da hora** (dois dias antes, um dia antes), fazer o mesmo procedimento.
- **Pedir data com folga:** se a necessidade real é dia 17, solicitar dia 19 ou 20.
- **Caso pessoal do instrutor:** conseguiu, "pela primeira vez", dilatar **mais de 90 dias** acima do prazo, com argumentação válida e fatos sólidos.

### Números, prazos e valores citados
| Item | Valor | Contexto |
|---|---|---|
| Artigo citado | art. 111 da Lei 14.133 | Prorrogação por fatos não atribuíveis ao contratado |
| Antecedência ideal | 3 dias antes do prazo final | Recomendação do instrutor |
| Datas do exemplo | final 17, ocorrido 16 | Caso fictício |
| Folga recomendada | 2 dias além do necessário | Ex.: pedir 19/20 para precisar de 17 |
| Maior dilação obtida | mais de 90 dias | Relato pessoal do instrutor |
| Dispensa do exemplo | 90.010/90.020 | Número fictício digitado no vídeo |

### Erros e alertas
- Pedir dilação sem argumento — "pode acabar sendo recusado".
- Alegar motivo genérico sem provar que o fato é externo e não houve negligência.
- Pedir "mais prazo" sem data específica.
- Deixar para pedir no último dia, sem comunicação prévia ao órgão.
- Confiar na citação do art. 111 e da jurisprudência sem conferir.
- Usar print como prova principal quando há e-mail ou ofício disponível.

---

## Limites, riscos e conferência humana
<!-- fonte: Aulas 16.2–16.6 -->

### Alucinação de jurisprudência
- É o risco mais concreto do módulo: no próprio vídeo, a IA citou acórdãos e depois admitiu que um deles não tinha sido confirmado integralmente (Aula 16.2).
- Em recurso, o instrutor já inclui a checagem no prompt: "verifique cada uma das leis e jurisprudências citadas para não ter risco de você me dar uma informação inexistente" (Aula 16.3).
- Em dilação, a peça sai com TCU e art. 111, mas a recomendação é sempre "dar uma conferidinha" (Aula 16.6).

### Informação desatualizada
- A IA pode usar decisão antiga. Se for o caso, pedir expressamente informações mais atuais.

### Saída incompleta
- No fluxo de fornecedores, a IA entrega parte da lista e só completa sob cobrança (Aula 16.4). O mesmo vale para contatos.

### Revisão humana obrigatória
- "As IAs estão cada vez mais atualizadas, porém não quer dizer que ela não cometa erros."
- Peças jurídicas têm de ser revisadas; recurso "é coisa de advogado", e situações específicas exigem profissional.

### Dados sensíveis e confidencialidade
> ⚠️ **Observação:** o curso orienta anexar editais, informar dados da empresa e colar trechos de processos no ChatGPT, mas **não trata de LGPD, confidencialidade, dados sensíveis nem de restrições contratuais ao uso de ferramentas de IA**. Essa é uma lacuna do material, não uma autorização: a ausência de alerta não deve ser lida como recomendação de expor dados sigilosos.

### Uso invertido da impugnação
> ⚠️ **Observação:** a Aula 16.3 ensina a usar a impugnação para **acrescentar** exigências restritivas e reduzir a concorrência, sem discutir os limites legais nem o risco de improcedência. O recurso é registrado como conteúdo do curso; a decisão de usá-lo exige análise jurídica própria.

### Ferramenta e versão
- O instrutor usa ChatGPT pago; a versão gratuita ajuda, mas com menos assertividade.
- Não há no módulo orientação sobre planos, limites de uso ou privacidade da conta.

---

## Glossário do módulo
| Termo | Como o curso usa |
|---|---|
| Prompt | Instrução completa enviada à IA; o módulo ensina a criar, testar e salvar os seus |
| Meta-prompt | Pedido para a própria IA gerar o prompt que será usado depois |
| ChatGPT | IA usada em todas as demonstrações; versão paga é a preferida do instrutor |
| Esclarecimento | Pedido formal de informação que falta no edital; a resposta vincula o processo |
| Impugnação | Peça para contestar (ou, no uso invertido, acrescentar) exigência do edital |
| Recurso | Peça contra a habilitação ou o julgamento de um concorrente |
| Contrarrazão | Defesa da própria habilitação contra recurso de concorrente |
| Peça jurídica | Documento formal do processo; esclarecimento, impugnação, recurso e contrarrazão |
| Atestado de capacidade técnica | Documento que comprova execução satisfatória de fornecimento/serviço |
| Nota fiscal | Comprova fornecimento prévio, mas não substitui atestado técnico |
| Carta de autorização do fabricante | Documento emitido pelo fabricante que, se exigido sem base, direciona o certame |
| Cadeia de fornecimento | Indústria produtora → distribuidores → revendedores → cliente final |
| Interpretação restritiva | Regra de leitura das exigências de habilitação: não podem ser ampliadas pelo intérprete |
| Dilação de prazo | Extensão do prazo de entrega, mediante justificativa aceita pelo órgão |
| Fato superveniente | Acontecimento externo e fora do controle do fornecedor, usado como motivação |
| Alucinação | Informação inventada ou não confirmada apresentada pela IA como verdadeira |
| PDF pesquisável | Edital cujo texto pode ser selecionado; condição para a IA analisar |
| PNCP | Portal citado para baixar editais |
| Compras.gov / Comprasnet | Sistemas de compra citados nas análises |
| Licitações-e (BLL) | Portal citado entre os sistemas possíveis |
| UASG | Campo de identificação da unidade compradora no prompt de análise |
| SRP | Sistema de registro de preços; a ATA tem validade própria |
| Trello | Ferramenta usada pelo instrutor para controlar processos, custos, datas e margem |

---

## Catálogo de prompts
| ID | Finalidade | Aula | Status |
|---|---|---|---|
| 16.2-A | Pedido de esclarecimento | 16.2 | Completo |
| 16.2-B | Impugnação de exigência de carta de fabricante | 16.2 | Completo |
| 16.2-C | Auditoria de jurisprudência e artigos | 16.2 | Completo |
| 16.2-D | Refazer a peça só com informação verificável | 16.2 | Completo |
| 16.3-A | Recurso contra habilitação com nota fiscal | 16.3 | Completo |
| 16.3-B | Refino jurídico da peça | 16.3 | Completo |
| 16.3-C | Contrarrazão pela cadeia de fornecimento | 16.3 | Completo |
| 16.3-D | Buscar contrarrazões que já funcionaram | 16.3 | Completo |
| 16.3-E | Impugnação para acrescentar exigências | 16.3 | Completo |
| 16.4-A | Meta-prompt de busca de fornecedores | 16.4 | Completo |
| 16.4-B | Prompt de fornecedores gerado pela IA | 16.4 | Parcial (leitura interrompida) |
| 16.4-C | Cobrar lista com ao menos 10 | 16.4 | Completo |
| 16.4-D | Contatos dos representantes | 16.4 | Completo |
| 16.4-E | Cobrar contatos faltantes | 16.4 | Completo |
| 16.4-F | Congelar o formato aprovado | 16.4 | Completo |
| 16.4-G | Prompt de resposta em blocos | 16.4 | Parcial (trecho final ininteligível) |
| 16.4-H | Fornecedores citados em licitações | 16.4 | Completo (íntegra na descrição) |
| 16.4-I | Marcas usadas pelos fornecedores | 16.4 | Completo |
| 16.4-J | Verificar confiabilidade dos sites | 16.4 | Completo |
| 16.5-A | Meta-prompt de análise de edital | 16.5 | Completo |
| 16.5-B | Análise de edital | 16.5 | Completo (íntegra na descrição) |
| 16.5-C | Reiniciar análise para novo edital | 16.5 | Completo |
| 16.5-D | Documentos e modelos de declaração | 16.5 | Completo |
| 16.6-A | Meta-prompt de dilação de prazo | 16.6 | Completo |
| 16.6-B | Prompt base de dilação | 16.6 | Parcial (reconstruído) |
| 16.6-C | Exigir jurisprudência e motivação | 16.6 | Completo |
| 16.6-D | Inserir situação fática e data | 16.6 | Completo (consolidado) |
| 16.6-E | Documentos para tornar a dilação irrecusável | 16.6 | Completo |

---

## Cheat sheet do módulo
| Se você precisa... | Regra prática | Detalhe |
|---|---|---|
| Criar qualquer prompt | Peça o prompt à IA antes da peça | "Me ajuda a criar um prompt para..."; depois descreva a situação |
| Esclarecer edital | 16.2-A | Sempre citar órgão, processo, item e dado faltante; a resposta vincula o pregoeiro |
| Impugnar exigência | 16.2-B + 16.2-C + 16.2-D | Auditar cada acórdão e refazer só com o que é rastreável |
| Recorrer | 16.3-A + 16.3-B | 20 minutos para manifestar intenção; revisão de advogado |
| Contrarrazoar | 16.3-C + 16.3-D | Interpretação restritiva; cadeia de fornecimento; conferir o texto do edital |
| Achar fornecedor barato | 16.4-A até 16.4-G | Iterar até vir lista com 10+, categorias e contatos |
| Validar fornecedor | 16.4-H + 16.4-I + 16.4-J | Link do processo, marca usada, Reclame Aqui e tempo de empresa |
| Validar marca | 16.4-I | Marca já usada em licitação é marca validada |
| Analisar edital | 16.5-B | PDF selecionável; estrutura fixa; nunca inventar |
| Trocar de edital | 16.5-C | Reiniciar contexto para não misturar informações |
| Montar documentação | 16.5-D | Checklist + modelos de declaração para copiar e colar |
| Pedir dilação | 16.6-A até 16.6-E | Prompt, situação, jurisprudência, data específica e provas |
| Aumentar chance de aceite | Ofício ou e-mail da transportadora | Prova formal vale mais que print; pedir 3 dias antes |
| Evitar alucinação | Pedir verificação explícita | 16.2-C, 16.3-A e conferência humana em toda peça |
| Reaproveitar o que funcionou | Congelar o formato e salvar | 16.4-F; guardar no controle de processos e no Trello |
| Trabalhar com segurança | Revisão humana e advogado | O curso não trata de LGPD nem de dados sensíveis |
