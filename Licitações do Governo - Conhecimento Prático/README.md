# Licitações do Governo — Conhecimento Prático

Base de conhecimento estruturada a partir dos **69 arquivos do curso "Licitações do Governo"**, destilados em **26 documentos de consulta** para uso por pessoas e agentes de IA.

O material original é composto de transcrições de vídeo e aulas ao vivo (**22h44min de gravação**). Aqui está apenas o conhecimento: conceitos, procedimentos, prazos, valores, regras de bolso, alertas e prompts — sem conversa fiada, marketing ou digressão.

- **26 documentos** · **~11.500 linhas** · **17 módulos cobertos**
- Fonte: `../Curso Licitações do Governo/`
- Nível: do zero à operação recorrente

---

## Como usar

### Pessoas
1. Comece pelo [mapa por situação](#mapa-de-consulta-por-situação) abaixo e vá direto ao arquivo do tema.
2. Cada documento tem: resumo, seções por aula, tabelas de números, erros/alertas, glossário e **cheat sheet** final.
3. Para uma visão de ponta a ponta, siga uma das [trilhas de leitura](#trilhas-de-leitura).

### Agentes de IA
1. Use o [`SKILL.md`](./SKILL.md) como contrato de comportamento — ele define como navegar esta base, o que não inventar e como citar.
2. Carregue apenas o arquivo do tema perguntado; a base é modular de propósito.
3. **Nunca** responda sobre prazo, valor ou exigência sem conferir no arquivo correspondente e no edital real.

---

## Índice dos documentos

| # | Arquivo | Tema | Nível | Aulas |
|---|---|---|---|---|
| 01 | [`01-fundamentos-e-primeiros-passos.md`](./01-fundamentos-e-primeiros-passos.md) | O que é licitação, caminhos de contratação, rotina e checklist inicial | iniciante | 1.1–1.3 |
| 02 | [`02-abertura-de-empresa.md`](./02-abertura-de-empresa.md) | MEI, ME/EPP, CNAE, custos, vantagens na disputa | iniciante | 2.1–2.3 |
| 03 | [`03-habilitacao-sicaf.md`](./03-habilitacao-sicaf.md) | SICAF níveis 1–4, documentos, validade, inabilitação | iniciante | 3.1–3.2 |
| 04 | [`04-atestados-balancos-declaracoes.md`](./04-atestados-balancos-declaracoes.md) | ACT, balanço patrimonial e declarações complementares | intermediário | 4.1–4.3 |
| 05 | [`05-dispensa-pregao-srp.md`](./05-dispensa-pregao-srp.md) | Fases da dispensa e do pregão, modos de disputa, SRP/ata | intermediário | 5.1–5.4 |
| 06 | [`06-portais-governamentais.md`](./06-portais-governamentais.md) | Portais de busca × participação, Comprasnet e PNCP na prática | intermediário | 6.1–6.4 |
| 07 | [`07-precificacao-e-impostos.md`](./07-precificacao-e-impostos.md) | Precificação MEI e ME/EPP, imposto embutido, margem | intermediário | 7.1–7.2 |
| 08 | [`08-logistica-e-fretes.md`](./08-logistica-e-fretes.md) | Transportadoras, precificação de frete, CIF × FOB | intermediário | 8.1–8.3 |
| 09 | [`09-busca-e-negociacao-fornecedores.md`](./09-busca-e-negociacao-fornecedores.md) | Prospecção e negociação de fornecedores, 4 orçamentos | intermediário | 9.1–9.2 |
| 10 | [`10-camaleonpro-prospeccao-precificacao.md`](./10-camaleonpro-prospeccao-precificacao.md) | Operação no Camaleon PRO, tela a tela | avançado | 10.1–10.5 |
| 11 | [`11-hacks-estrategias-e-armadilhas.md`](./11-hacks-estrategias-e-armadilhas.md) | Golpes, dilação de prazo, negociação pós-homologação, crédito, proposta | intermediário | 11.1–11.6 |
| 12 | [`12-catalogo-nichos-e-fornecedores.md`](./12-catalogo-nichos-e-fornecedores.md) | 20 nichos e 36 fornecedores validados | iniciante | 12.1–12.2 |
| 13 | [`13-pecas-juridicas.md`](./13-pecas-juridicas.md) | Impugnação, esclarecimento, recurso, contrarrazões | avançado | 13.1–13.4 |
| 14 | [`14-tributacao-nota-fiscal.md`](./14-tributacao-nota-fiscal.md) | Nota fiscal, DIFAL, ST, balanço e triangulação | avançado | 14.1–14.4 |
| 15 | [`15-dispensa-na-pratica.md`](./15-dispensa-na-pratica.md) | Caso real completo: PNCP → edital → fornecedor → Comprasnet → disputa | intermediário | 15.1–15.5 |
| 16 | [`16-ia-nas-licitacoes.md`](./16-ia-nas-licitacoes.md) | 28 prompts, método de trabalho e limites da IA | intermediário | 16.1–16.6 |
| 17.1 | [`17-01-dificuldades-iniciais.md`](./17-01-dificuldades-iniciais.md) | Objeções do iniciante, burocracia, capital, mentalidade | iniciante | 17.1 |
| 17.2 | [`17-02-identificar-oportunidades.md`](./17-02-identificar-oportunidades.md) | Funil de oportunidade, margem, nichos, timing, sinais de roubada | intermediário | 17.2 |
| 17.3 | [`17-03-passo-a-passo-dispensa-eletronica.md`](./17-03-passo-a-passo-dispensa-eletronica.md) | Dispensa ao vivo, etapa por etapa, estratégia de lance | intermediário | 17.3 |
| 17.4 | [`17-04-analise-de-edital-e-duvidas.md`](./17-04-analise-de-edital-e-duvidas.md) | Método dos 5 pontos focais e 41 dúvidas respondidas | intermediário | 17.4 |
| 17.5 | [`17-05-assessoria-e-trafego-pago.md`](./17-05-assessoria-e-trafego-pago.md) | Vender assessoria, precificação, Instagram e tráfego pago | intermediário | 17.5 |
| 17.6 | [`17-06-primeira-venda-e-capital.md`](./17-06-primeira-venda-e-capital.md) | Primeira venda, CNAEs, atestado via B2B, fluxo de caixa | iniciante | 17.6 |
| 17.7 | [`17-07-apos-ganhar-o-processo.md`](./17-07-apos-ganhar-o-processo.md) | Convocação, empenho, entrega, atestado e cobrança | intermediário | 17.7 |
| 17.8 | [`17-08-registro-de-precos-e-duvidas.md`](./17-08-registro-de-precos-e-duvidas.md) | SRP na prática: pedido mínimo, aditivo, precificação por cenário | intermediário | 17.8 |
| 17.9 | [`17-09-triangulacao-de-nota-e-duvidas.md`](./17-09-triangulacao-de-nota-e-duvidas.md) | Triangulação formal, riscos, ICMS/DIFAL entre estados | avançado | 17.9 |
| 17.10 | [`17-10-vendas-para-prefeituras.md`](./17-10-vendas-para-prefeituras.md) | CAPAG, portais municipais, preço, caixa e relação com a prefeitura | intermediário | 17.10 |

> O Módulo 00 (Suporte Técnico) continha apenas contatos de suporte e foi omitido. A Aula 11.6 está duplicada na origem (transcrição idêntica à 11.5); o documento registra a lacuna. A Aula 12.1 é duplicata da 9.2.

---

## Mapa de consulta por situação

| Se você precisa... | Consulte | Seção/atalho |
|---|---|---|
| Entender o que é licitação e por onde começar | 01 | Aula 1.1, roster "Beabá" |
| Abrir MEI, escolher CNAE ou migrar para ME/EPP | 02 | Aulas 2.1–2.3 |
| Habilitar a empresa no SICAF (níveis 1 a 4) | 03 | Aula 3.2 (prática) |
| Saber o que é ACT e como conseguir | 04 | Aula 4.1 |
| Entender balanço patrimonial para habilitação | 04, 14 | Aula 4.2; 14.3 |
| Listar as declarações complementares | 04 | Aula 4.3 |
| Escolher entre dispensa, pregão e SRP | 05 | Comparativo final |
| Entender as fases da dispensa e do pregão | 05 | Aulas 5.2 e 5.4 |
| Dominar modos de disputa (aberto, aberto/fechado, reset, iminência) | 05 | Aula 5.3 |
| Entender ata de registro de preços, carona e pedido mínimo | 05, 17.8 | Aula 5.3; 17.8 |
| Descobrir editais e distinguir portal de busca × participação | 06 | Aula 6.1 |
| Operar o Comprasnet (cadastro, proposta, lances, chat) | 06, 15 | Aulas 6.2 e 6.4; 15.4–15.5 |
| Buscar no PNCP e achar a "fonte" do processo | 06, 15 | Aula 6.3; 15.1 |
| Precificar produto como MEI | 07 | Aula 7.1 |
| Precificar como ME/EPP com imposto embutido | 07 | Aula 7.2 |
| Calcular frete e decidir CIF × FOB | 08 | Aulas 8.2 e 8.3 |
| Achar e negociar fornecedor (mínimo 4 orçamentos) | 09 | Aula 9.2 + checklist |
| Prospectar no Camaleon PRO, tela a tela | 10 | Aulas 10.1–10.5 |
| Prevenir golpe de fornecedor e checar sinais de alerta | 11 | Aulas 11.1–11.2 |
| Pedir dilação de prazo | 11, 16, 17.4 | Aula 11.3; prompts 16.6 |
| Negociar depois de ganhar (desconto, empenho) | 11, 17.7 | Aula 11.4; 17.7 |
| Encontrar crédito/capital de giro | 11, 17.6, 17.10 | Aula 11.5; 17.6; 17.10 |
| Montar a proposta sem desclassificar | 11, 15 | Aula 11.6 (lacuna); 15.4 |
| Escolher nicho de entrada | 12 | Índice dos 20 nichos |
| Redigir impugnação, esclarecimento, recurso ou contrarrazão | 13, 16 | Comparativo; prompts 16.2–16.3 |
| Emitir nota fiscal ao governo | 14 | Aula 14.1 |
| Entender DIFAL e Substituição Tributária | 14 | Aula 14.2 |
| Fazer triangulação de nota e avaliar riscos | 14, 17.9 | Aula 14.4; 17.9 |
| Executar uma dispensa do começo ao fim | 15, 17.3 | Fluxo operacional completo |
| Usar IA para analisar edital, achar fornecedor ou escrever peça | 16 | Catálogo de prompts |
| Destravar as objeções iniciais e escolher por onde começar | 17.1 | Objeções e passo a passo |
| Qualificar oportunidades e reconhecer "roubada" | 17.2 | Funil e sinais de roubada |
| Analisar edital em minutos | 17.4 | Método dos 5 pontos focais |
| Vender assessoria ou usar tráfego pago | 17.5 | Modelo, preço e funil |
| Fechar a primeira venda e proteger o caixa | 17.6 | Primeira venda e fluxo de caixa |
| Saber o que fazer após ganhar o processo | 17.7 | Ciclo pós-vitória |
| Precificar SRP por cenário de quantidade | 17.8 | Precificação por cenário |
| Vender para prefeituras e municípios | 17.10 | CAPAG e portais municipais |

---

## Trilhas de leitura

### Do zero ao primeiro contrato
`01 → 02 → 03 → 12 → 06 → 15 → 17.3 → 17.7`

Abre empresa, habilita no SICAF, escolhe nicho, aprende a buscar, participa de uma dispensa real e acompanha até o pagamento.

### Operação e margem
`05 → 07 → 08 → 09 → 10 → 17.2 → 17.8`

Modalidades, precificação, frete, fornecedores, prospecção e precificação de SRP — o núcleo de quem já está no jogo.

### Jurídico e conformidade
`13 → 16 → 17.4 → 14`

Peças jurídicas, IA para redigir, análise de edital e as obrigações fiscais/contábeis que sustentam a habilitação.

### Escala, capital e serviços
`11 → 17.5 → 17.6 → 17.10`

Crédito, assessoria como negócio, gestão de caixa e o mercado municipal.

---

## Regras de ouro do curso

Destiladas de todos os módulos. Cada uma tem o arquivo de origem ao lado — confira o contexto antes de aplicar.

| Regra | Detalhe | Origem |
|---|---|---|
| **Cadastre a proposta no valor de referência** | O valor do órgão, ou no máximo R$ 1 acima. Nunca muito distante. | 05 |
| **Margem mínima de 25%** | Régua usada em precificação e em decisão de lote. Abaixo disso, a operação não se paga. | 05, 17.8 |
| **Só compre do fornecedor com empenho no e-mail** | Empenho no portal de transparência pode ser revogado; o prazo de entrega só conta do e-mail. | 05, 17.7 |
| **Pelo menos 4 orçamentos por item** | Com cobertura de preço entre fornecedores concorrentes. | 09 |
| **Nunca use a descrição do portal** | A descrição real está no termo de referência (dispensa) ou no edital (pregão). ~95% das vezes a do portal não é a que o órgão quer. | 17.4 |
| **Leia os 5 pontos focais do edital** | Descrição, prazo de entrega, local de entrega, amostra e habilitação. O resto é para o órgão. | 17.4 |
| **Impugnação e esclarecimento: até 3 dias úteis antes da sessão** | Podem ser feitos por qualquer pessoa, inclusive quem não vai participar (impugnação). | 13 |
| **Recurso: intenção em 20 minutos após habilitar todos** | Depois, razões em 3 a 10 dias úteis. Contrarrazões em 3 a 5 dias úteis. Prazos variam por edital. | 05, 13 |
| **Mantenha o chat aberto durante toda a sessão** | A diligência dá 10 a 15 minutos para corrigir documentação. Quem não responde é desclassificado. | 05 |
| **"Verdinho na tela" não é contrato** | Só é vitória com aceito → habilitado → homologado → adjudicado. | 01, 05 |
| **No modo aberto, lance nos últimos 2 minutos reinicia o relógio** | A disputa por item tem 10 minutos, mas pode se estender indefinidamente. | 05 |
| **No aberto/fechado, a fase fechada exige estar até 10% do primeiro** | Senão, o órgão convoca no mínimo 3 empresas. | 05 |
| **Precifique SRP por quantidade, não pelo total da ata** | Saiba o custo de fornecer 1, 10, 50, 100, 300, 500 e 1.000 unidades. | 05, 17.8 |
| **A carona é opcional para o fornecedor** | Avalie frete e distância antes de aceitar. | 05 |
| **Contrate frete sobre o valor de custo** | Referência citada: 3% a 7% do valor da mercadoria. CIF/FOB mudam quem paga. | 08 |
| **Antes de comprar, valide o fornecedor** | Nota de revenda, CNAE, prazo de entrega, site ativo, Reclame Aqui e tempo de empresa. | 09, 16 |
| **Não dependa de um fornecedor só** | Reposição e novas redes geram novas oportunidades. | 01 |
| **Documento vencido derruba o lance** | SICAF e certidões em dia antes de disputar. | 01, 03 |
| **O limite da dispensa é do órgão, não seu** | R$ 62 mil (comuns) e R$ 125 mil (maior valor) são tetos de contratação do órgão; você pode vender mais que isso no mês. Valores do curso — confira atualização anual. | 05 |
| **Confira o CAPAG antes de vender a município** | Capacidade de pagamento do ente define o risco de receber. | 17.10 |
| **Triangulação exige dois aceites** | Fornecedor emite nota de remessa e transportadora aceita o transporte. Riscos fiscais: avalie a legitimidade. | 14, 17.9 |

---

## Avisos e limitações

1. **Material derivado de curso, não é assessoria jurídica, contábil ou tributária.** Decisões reais devem ser validadas por profissional habilitado e pelo edital do processo.
2. **O curso é de 2026 e os valores legais mudam.** Limites de dispensa, teto do MEI, alíquotas e prazos devem ser conferidos na legislação vigente (Lei 14.133/2021 e atualizações) antes de qualquer decisão.
3. **Prazos variam por edital e plataforma.** Os números aqui são referências do curso, não garantias.
4. **Transcrições por reconhecimento de voz.** Trechos ambíguos foram sinalizados com `> ⚠️ **Observação:**` em cada arquivo. Erros inequívocos de ASR foram corrigidos; o resto foi preservado.
5. **Aulas com lacuna ou duplicidade na origem:**
   - Aula 11.6 (Como Preparar a Proposta) tem transcrição idêntica à 11.5 — o conteúdo real não está disponível.
   - Aula 12.1 é a mesma mentoria da 9.2; a destilação está em `09`.
   - Aula 17.4 anuncia uma análise de edital ao vivo que não ocorre na gravação.
   - O catálogo 12.2 não traz faixas de preço/margem na conversão disponível.
6. **O Módulo 00** (Suporte Técnico) foi omitido por conter apenas contatos de suporte.

---

## Metodologia

- **Entrada:** 69 arquivos markdown com transcrições integrais (vídeo e aulas ao vivo).
- **Processo:** leitura integral aula por aula → extração do conhecimento → descarte de ruído (saudações, comandos de produção, marketing, digressões, repetições) → consolidação por tema → validação de números e nomes contra a fonte.
- **Saída:** um documento por módulo; o Módulo 17 (10 mentorias ao vivo) foi dividido em 10 documentos por ser material extenso e disperso.
- **Estrutura de cada documento:** frontmatter (título, módulo, aulas de origem, tags, nível) → resumo executivo → seções por aula → tabelas de números/prazos → erros e alertas → glossário → cheat sheet.
- **Rastreabilidade:** cada seção cita a aula de origem em um comentário `<!-- fonte: Aula X.Y -->`.
- **Fidelidade:** nenhum dado foi acrescentado de fora do curso. Onde a fonte era ambígua ou omissa, há observação explícita em vez de preenchimento inventado.

---

## Skill de IA

O arquivo [`SKILL.md`](./SKILL.md) transforma esta base em uma skill consultável por agentes. Para instalar:

```bash
# opção 1: symlink (mantém a base sincronizada)
ln -s "$(pwd)" ~/.claude/skills/licitacoes-governo

# opção 2: copiar
cp -R "$(pwd)" ~/.claude/skills/licitacoes-governo
```

Depois disso, a skill aparece como `licitacoes-governo` e pode ser invocada em qualquer projeto.
