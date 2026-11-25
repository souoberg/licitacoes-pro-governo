---
título: "Tributação, Nota Fiscal, DIFAL/ST e Balanço"
módulo: "14 — Hugo Pereira Contador | DIFAL, STs e Notas Fiscais"
aulas_origem:
  - "14.1 — Como emitir NOTA FISCAL com SEBRAE"
  - "14.2 — DIFAL e Substituições Tributárias"
  - "14.3 — Balanço Patrimonial"
  - "14.4 — Triangulação de Nota"
tags: [tributacao, nota-fiscal, difal, substituicao-tributaria, balanco-patrimonial, triangulacao, contabilidade]
nível: intermediário
---

# 14 — Tributação, Nota Fiscal, DIFAL/ST e Balanço

**Em uma frase:** Emitir nota fiscal para o governo, colocar DIFAL e Substituição Tributária na conta antes do lance, manter um balanço patrimonial que passa na habilitação e, quando o fornecedor não entrega no órgão, operar a triangulação de nota — quatro frentes contábeis que decidem se a venda acontece e se a margem sobrevive.

**O que este módulo entrega:**
- O passo a passo completo de emissão de NFe no emissor gratuito do SEBRAE, do cadastro da empresa ao salvamento da nota, com CFOP, NCM e CST.
- A distinção entre a nota de revenda (fornecedor → você) e a nota de venda ao governo (você → órgão), e os erros que invalidam ou encarecem a emissão.
- O que é DIFAL, quando ele é cobrado na saída e na entrada, e como calcular a diferença de alíquota entre estados, com exemplos numéricos.
- O que é Substituição Tributária, por que ela existe, quanto pode custar (15% a 40%) e a armadilha de ser o "primeiro da cadeia" no seu estado.
- O que o edital exige quando pede balanço patrimonial: os documentos do pacote, os índices, o registro no SPED ou na Junta Comercial, o balanço de abertura e quando é dispensado.
- O funcionamento da triangulação de nota (venda à ordem), com as três notas envolvidas, os riscos fiscais e a resistência do mercado.

**Quando consultar este documento:** para emitir a primeira nota fiscal a um órgão, entender por que a nota foi rejeitada ou "não vale nada", calcular se o preço cobre DIFAL/ST, montar ou cobrar o balanço patrimonial exigido na habilitação, ou avaliar se vale fazer triangulação de nota em uma entrega direta ao órgão.

> ⚠️ **Observação:** as aulas são conduzidas por um contador convidado (Hugo Pereira) e têm caráter prático. O módulo não cita artigos de lei, com exceção da Lei 14.133 no tema do balanço. Trechos truncados ou ambíguos da transcrição estão sinalizados ao longo do documento.

---

## Aula 14.1 — Como emitir nota fiscal com o emissor do SEBRAE
<!-- fonte: Aula 14.1 -->

**Resumo:** Demonstração prática de emissão de NFe no emissor gratuito do SEBRAE, do cadastro da empresa e do cliente ao cadastro do produto e à emissão. A dinâmica vale para MEI, ME e EPP e serve tanto para vendas ao governo quanto para vendas a outras empresas; muda apenas o layout do sistema.

### Modelo, alcance e pré-requisitos
- **Modelo emitido:** NFe (nota fiscal eletrônica, modelo 55). A dinâmica é a mesma para **MEI, ME e EPP**.
- **Alcance:** serve para vendas ao governo e também para vendas a outras empresas — a sistemática é a mesma.
- **Certificado digital — obrigatório.** Não há emissão por procuração nem por assinatura física. O certificado digital é uma assinatura eletrônica e serve para:
  - emitir notas fiscais (finalidade principal);
  - assinar propostas;
  - entrar em portais — o GOV tem a opção de acesso com certificado, a Secretaria de Fazenda também, e alguns municípios.
- **Sistema emissor — obrigatório.** Não existe sistema do próprio governo que faça a emissão. O curso usa o **emissor gratuito do SEBRAE**, apontado como a opção da maioria no começo; cita também sistemas pagos, entre eles o Bling.

> ⚠️ **Observação:** a transcrição registra o nome de um dos sistemas pagos como "Quero Fatorar"; o nome pode estar incorreto.

- **Cadastro no SEBRAE:** feito pelo **dono da empresa**, com CPF e senha. Se não for o dono, não resolve.
- **Inscrição estadual:** só é possível emitir nota fiscal com inscrição estadual. A inscrição municipal é para nota de serviço, que não é o foco da aula.

### Passo a passo 1 — Configuração da empresa
1. Acessar o **emissor do SEBRAE** (busca no Google) e entrar com CPF e senha.
2. Abrir **Ajustes e configurações da empresa**.
3. Preencher os dados da empresa: nome fantasia, razão social, e-mail, telefone, ramo de atuação (o exemplo é "comércio varejista especializado"), inscrição estadual, fuso horário e endereço. Fuso e endereço geralmente já vêm preenchidos.
4. Anexar o **certificado digital** e salvar.
5. Abrir **Configurações fiscais** e definir o **regime fiscal / regime tributário**: Simples Nacional, MEI, Lucro Presumido ou Lucro Real. Ao marcar MEI, o campo fica travado. Empresas normais e do Simples selecionam Simples Nacional — a não ser que tenham extrapolado o limite de receita bruta.
6. Abrir **Ajustes → NFe** e conferir:
   - **Ambiente:** precisa estar em **produção**. Em homologação/teste, você pode emitir até 100 notas que não valem nada e o fornecedor não aceita.
   - **Número da próxima NF:** 1, para quem nunca emitiu.
   - **Série:** 1.
   - **Tipo do frete:** depende da operação; não tem muita importância na nota, só quando houver transportadora.
   - **Inscrição do substituto tributário:** não precisa preencher.
   - **Orientação da impressão:** manter retrato.
7. Salvar. A empresa está apta a emitir.
8. **Credenciamento na Secretaria de Fazenda:** alguns estados exigem credenciamento na SEFAZ antes de emitir. Costuma levar algumas horas ou, no máximo, um a dois dias e pode ser feito pelo contador; fazer por conta própria, entrando em contato com a SEFAZ, é "um pouquinho mais cansativo".

> **Atenção:** o erro mais caro de configuração é emitir em ambiente de homologação. A nota existe na tela, mas não tem valor fiscal e o fornecedor não a aceita.

### Passo a passo 2 — Cadastro do cliente
1. Abrir **Cadastro → Clientes → Adicionar novo**.
2. Marcar **pessoa jurídica**.
3. Informar o **CNPJ** e clicar em **consultar** para preencher automaticamente os dados.
4. Definir **contribuinte** ou **não contribuinte**:
   - a maioria dos órgãos é não contribuinte ou contribuinte de ICMS — se uma opção der erro, tentar a outra;
   - Sebrae, empresas públicas, Petrobras e EBC são contribuintes: marcar contribuinte e buscar a inscrição estadual delas.
5. Telefone, e-mail, site e observação não são obrigatórios. O e-mail do destinatário pode ser informado. Marcar **consumidor final** — no caso dos órgãos, geralmente é.
6. **Conferir o endereço** preenchido automaticamente.

> **Atenção:** muitas transportadoras se baseiam no endereço da nota fiscal para entregar. Endereço errado no cadastro do cliente vira erro de entrega.

### Passo a passo 3 — Cadastro dos produtos
1. Abrir **Cadastro → Produtos → Adicionar novo**.
2. Se o produto tiver **código de barras**, buscá-lo no campo correspondente: o sistema faz um pré-cadastro padrão. Se não tiver, ou se o código não estiver em mãos, clicar em **inserir dados** e preencher manualmente.
3. **Descrição:** pode copiar a descrição da nota de compra, incluindo marca e modelo.
4. **Tipo do item:** geralmente "produto"; o julgamento entre kit, insumo ou brinde é de quem cadastra.
5. **Unidade:** geralmente "unidade", porque os órgãos costumam comprar por unidade. Opções: caixa, fardo, hora, quilo e unidade. Há casos específicos — o curso cita uma ata de mangueira vendida por metro.
6. **Categoria e subcategoria:** precisam ser criadas; campo voltado a quem tem comércio.
7. **Marca, modelo e tag:** não precisam ser preenchidos (o modelo pode ir na descrição).
8. **Custo:** não precisa preencher. O sistema foi idealizado pelo SEBRAE como gerencial (custos, lucro, despesas e venda), mas, na prática, isso não acontece — basta informar o **valor de venda**.
9. **Venda atacado × varejo:** pode marcar venda varejo mesmo vendendo no atacado. A distinção serve ao cálculo automático do sistema: por exemplo, "acima de 6 unidades eu dou desconto" — marca-se venda atacado com valor menor e quantidade mínima de 6.
10. Abrir a aba **Fiscal** e preencher:
    - **Tipo:** **material de uso e consumo** para itens de uso e consumo diário (caneta, lápis, papel higiênico) ou **ativo imobilizado** para bens de longa duração (computador, mesa). As demais opções raramente se aplicam.
    - **NCM:** pesquisar no Google ou consultar a nota de entrada.
    - **Origem:** nacional, estrangeira ou parte nacional/parte estrangeira.
    - **CST:** não precisa preencher — o sistema preenche sozinho na emissão.
11. Salvar.

> **Dica de ouro:** o NCM precisa estar certo, principalmente para quem não é MEI. A base dos benefícios tributários é o NCM. Se você vende telha — produto com ST e com benefício — e cadastra o NCM como "outros materiais de construção", não consegue o benefício e paga imposto cheio.

> ⚠️ **Observação:** o curso trata apenas do CST, preenchido automaticamente; não detalha CSOSN nem a distinção entre regimes nesse campo.

### Passo a passo 4 — Emissão da NFe
1. Abrir **Emissão → Emissão de NFe → Adicionar novo**.
2. **Tipo da nota:** NFe; **tipo de operação:** nota de saída (venda).
3. Selecionar o cliente — o sistema já traz a condição de contribuinte definida no cadastro.
4. Em **Configurações da operação**, escolher a natureza: venda normal, transferência, outras saídas ou devolução. O sistema restringe as opções conforme a UF do emitente e do destinatário: uma empresa de São Paulo vendendo para Brasília só recebe a opção "venda fora do estado".
5. Definir o **CFOP** — "é o que manda na operação": ele diz se é venda, transferência, devolução, venda com substituição tributária (benefício) ou venda com regime monofásico (benefício). O curso usa o genérico **6102 — venda de mercadoria adquirida ou recebida de terceiro**. Quem fabrica a própria mercadoria usa CFOP diferente.
6. Incluir o item (exemplo: 100 metros de mangueira), com quantidade e valor unitário. Se necessário, acrescentar desconto — para o governo, geralmente não há —, frete, outra despesa, seguro e transportadora.
7. Salvar.
8. No campo **Observações**, informar **dados bancários** (vários órgãos pedem; o instrutor informa mesmo quando não pedem) e o **número do empenho** (exemplo citado: empenho 35 de 2027). Isso evita que o servidor precise procurar o empenho e agiliza o recebimento.
9. Conferir a prévia antes de emitir: tomador, valor total da nota e detalhamento do item — código do produto (definido por você no cadastro), modelo, NCM, CST (preenchido automaticamente), CFOP, quantidade, valor unitário e valor total. As observações adicionais aparecem na parte inferior.

> **Atenção:** em MEI e empresas do Simples Nacional, os campos de imposto da nota vêm **zerados** — e é para manter zerado. Se vier valor, está errado. A exceção é a empresa de **Lucro Presumido**, que terá destaque de imposto; segundo o curso, é a empresa que geralmente fatura acima de R$ 200 mil por mês.

### Nota de venda ao governo × nota de revenda
| Nota | Quem emite → quem recebe | Papel na operação | Código citado |
|---|---|---|---|
| Nota de revenda (nota de venda normal, modelo 55) | Fornecedor → você | Comprova a entrada da mercadoria na sua empresa e dá base para revender; não exige campo específico | 5102 (dentro do estado) ou 6102 (fora do estado) — referência da Aula 14.4 para MEI em nota normal |
| Nota de venda ao governo (nota de saída) | Você → órgão | Venda ao poder público; CFOP depende da operação | 6102 genérico na venda de mercadoria de terceiro (Aula 14.1); 5120 ou 6120 na venda à ordem (Aula 14.4) |
| Nota de simples remessa | Fornecedor → órgão | Apenas acompanha o trânsito da mercadoria, sem valor fiscal; deve referenciar a sua nota de venda | Citada na Aula 14.4 |

Regras adicionais da emissão ao governo:
- Desconto praticamente não se aplica em venda ao governo.
- Empenho e dados bancários nas observações são rotina recomendada.
- A configuração dentro/fora do estado é definida pela UF do destinatário.
- A nota de saída pode ser venda, transferência, devolução ou outras saídas — o CFOP é que identifica o que está acontecendo.

### Números, prazos e limites citados
| Item | Valor | Contexto |
|---|---|---|
| Modelo da nota | NFe / modelo 55 | Mesma dinâmica para MEI, ME e EPP |
| Primeira nota emitida | Número 1, série 1 | Configuração inicial do emissor |
| Notas emitidas em homologação | Até 100, sem valor | Fornecedor não aceita |
| Credenciamento na SEFAZ | Algumas horas a 1–2 dias | Exigido em alguns estados |
| Quantidade mínima de atacado (exemplo) | 6 unidades | Exemplo de configuração de venda atacado |
| Faturamento citado para Lucro Presumido | Acima de R$ 200 mil/mês | Único regime em que a nota traz imposto destacado |
| Item do exemplo de emissão | 100 metros de mangueira | Venda por metro, não por unidade |

### Erros comuns de emissão
- Emitir em **ambiente de homologação** e descobrir depois que as notas não valem nada.
- Cadastrar o **NCM errado** e perder o benefício de ST (caso da telha), pagando imposto cheio.
- Não conferir o **endereço do destinatário** — a transportadora entrega no endereço da nota.
- Tentar emitir **sem inscrição estadual**.
- Não fazer o **credenciamento na SEFAZ** nos estados que exigem.
- Usar **CFOP de revenda** para mercadoria fabricada por você.
- Fazer o cadastro no SEBRAE em nome de quem não é o dono da empresa.
- Deixar de informar **empenho** e **dados bancários** nas observações, atrasando o recebimento.
- Estranhar imposto destacado em nota de MEI ou Simples — o correto é zerado.

---

## Aula 14.2 — DIFAL e Substituições Tributárias
<!-- fonte: Aula 14.2 -->

**Resumo:** Explica o Diferencial de Alíquota (DIFAL) como a diferença entre a alíquota interna do estado de destino e a alíquota interestadual, mostra quando ele é cobrado na saída e na entrada, e apresenta a Substituição Tributária como estratégia de arrecadação concentrada na indústria — com o alerta de que, ao ser o primeiro da cadeia no seu estado, você pode ser cobrado como se fosse a indústria.

### O que é DIFAL
- DIFAL é a **diferença de alíquota entre os estados**.
- Cada estado tem uma **alíquota interna** (venda dentro do próprio estado) e uma **alíquota externa/interestadual** (venda para fora).
- A alíquota interna costuma ser bem mais alta: no **DF, 20%**. A interestadual, para os outros estados, costuma ser **12%**.
- Lógica: na venda interna, o estado não divide o ICMS com ninguém e cobra a alíquota cheia; na venda interestadual, parte do ICMS é paga no estado de origem e parte no estado de destino.

### Quem paga — e o que o STF decidiu
- Empresas do **Simples Nacional** pagam o ICMS dentro da guia do Simples (DAS); o **MEI** paga o ICMS dentro da guia do MEI.
- Em tese, toda operação com ICMS já estaria englobada nessa guia.
- O **STF decidiu** que não: nas operações com diferencial de alíquota, o DIFAL também tem de ser recolhido pelas empresas do Simples.

### DIFAL de saída — exemplo numérico
| Etapa | Alíquota | Conta |
|---|---|---|
| Alíquota interna de São Paulo (hipótese do exemplo) | 20% | Premissa do curso |
| Alíquota interestadual Brasília → São Paulo | 12% | Venda para fora do DF |
| DIFAL | 8% | 20% − 12% |

Fluxo do exemplo (notebook vendido de Brasília para São Paulo):
1. Você vende e paga normalmente a sua guia do DAS.
2. Quando a mercadoria chega a São Paulo, o estado de destino cobra de você os **8%** restantes.

### DIFAL de entrada — antecipação tributária
- A maioria dos estados **não** cobra na entrada. Citados como estados que cobram: **Mato Grosso do Sul, Alagoas, Rondônia e, segundo o instrutor, Amazonas**.
- Nesses estados, a cobrança aparece com outro nome — **antecipação tributária** ou **antecipação de ICMS** —, mas é o mesmo DIFAL, apenas na entrada.
- Exemplo: compra de São Paulo para o Mato Grosso do Sul.
  - Alíquota interna do MS: **19%**.
  - Alíquota interestadual de São Paulo, conforme o curso: **7%**, paga pelo fornecedor dentro de São Paulo.
  - Ao cruzar a barreira e entrar no MS, o estado exige a complementação e cobra **de você, comprador** (não do fornecedor), a diferença — **12%** (19% − 7%).
- Vale pesquisar se o seu estado adota a cobrança na entrada.

> ⚠️ **Observação:** o curso simplifica o regime, tratando a alíquota interestadual como um valor único por estado (12% no primeiro exemplo, 7% em São Paulo no segundo), sem detalhar as regras de regionalização.

### Produtos sem ICMS
- Arroz, feijão e produtos da cesta básica em geral **não têm ICMS** de um estado para o outro: é a chamada **alíquota zero**, produtos isentos de tributação.
- Risco: pagar imposto que não é devido por não conhecer a especificidade do produto.

### Substituição Tributária (ST)
**O que é:** estratégia do Estado para arrecadar apesar da sonegação fiscal, concentrando o recolhimento do ICMS da cadeia inteira em um único elo — a indústria.

**Por que surgiu — o exemplo da cerveja:**
- As distribuidoras de bairro não emitiam nota fiscal.
- Fiscalizar a indústria é fácil (são poucas); fiscalizar o atacado também (não são tantos); fiscalizar o distribuidor de bairro é difícil — há bairros com 5 ou 6, muitos funcionam em contraturno, à noite, quando a fiscalização está fechada.
- Solução: a indústria passou a recolher o imposto de **toda a cadeia** e a embutir esse custo no preço.

**Cadeia do exemplo:** indústria → atacadista grande → atacadista menor → distribuidor de bairro → consumidor. Nessa cadeia inteira, quem paga todo o ICMS é a indústria.

**Efeito para quem revende:**
- Produto ST, em tese, é bom: comprando no seu estado para vender no seu estado, ou em estados conveniados, o ICMS já pago na indústria não é pago de novo.
- A guia do Simples que poderia iniciar em **4%** pode cair para **2,64%**.

**Regras são estaduais:**
- O ICMS é imposto estadual; cada estado define suas regras.
- Um produto pode ser ST em um estado e não ser ST em outro — e isso acontece bastante.
- Estados com pouca indústria tendem a eleger produtos ST: cerveja, por exemplo, tem cerca de três grandes indústrias que concentram 80% do mercado.

### A armadilha do "primeiro da cadeia"
Cenário: você compra um celular de São Paulo, onde o produto **não é ST**, e ele entra em Brasília, onde o produto **é ST**.
- Em São Paulo, o fornecedor pagou a alíquota interestadual (7%, conforme o exemplo do curso).
- A análise do DF não é sobre a compra em outro estado: você é o **primeiro a estar com o celular no DF**, o primeiro da cadeia — o estado trata você **como se fosse a indústria**, na mesma lógica de uma importação.
- Vendendo ao governo, não há ninguém abaixo de você para aproveitar o imposto, e o órgão, apesar de contribuinte de ICMS, não faz diferença nessa conta.
- A Secretaria de Fazenda, segundo o curso, "não está nem aí": quer arrecadar e cobra a ST de você.
- **Alíquotas de ST citadas: 15%, 25%, 35%, podendo chegar a 40%, dependendo do produto.**

> **Atenção:** é esse cenário que transforma uma cotação aparentemente lucrativa em prejuízo. A ST de 15% a 40% pode ser cobrada de você por ser o primeiro da cadeia no seu estado.

### Onde consultar
| Tributo | Onde buscar |
|---|---|
| DIFAL | O curso menciona uma tabela que tentaria disponibilizar como base |
| ST | Legislação estadual, produto por produto, ou uma boa contabilidade |

### Impacto na precificação de licitação
O que precisa entrar na conta antes do lance, conforme os casos citados:
- **Venda interestadual:** a diferença entre a alíquota interna do destino e a interestadual é cobrada de você depois da venda (8% no exemplo).
- **Estado que cobra na entrada:** a diferença é cobrada antes de você vender — no exemplo MS/SP, 12% sobre a operação.
- **Produto ST no seu estado e você como primeiro da cadeia:** a ST de 15% a 40% é cobrada de você.
- **Produto isento:** não embutir imposto que não é devido.
- **Produto ST comprado e vendido na mesma cadeia estadual:** o DAS pode cair de 4% para 2,64% — benefício que muda a margem.

> **Dica de ouro:** é muito importante ter uma contabilidade que conheça essas situações "para você não ser pego de surpresa — tanto para o bem quanto para o mal".

> **Dica:** para descobrir o ST de um produto, é preciso identificar a legislação aplicável e lê-la — cerca de 4 a 5 horas para quem não domina o assunto, contra 5 a 10 minutos para um contador. Nesse tempo, você deixa de cotar e buscar processos. Delegar o cálculo costuma custar menos do que o tempo perdido.

### Números, alíquotas e prazos citados
| Item | Valor | Contexto |
|---|---|---|
| Alíquota interna no DF | 20% | Exemplo do curso |
| Alíquota interestadual usual | 12% | "Pros outros estados" |
| Alíquota interna de São Paulo (hipótese) | 20% | Premissa do exemplo de saída |
| DIFAL de saída no exemplo | 8% (20% − 12%) | Brasília → São Paulo |
| Alíquota interna do Mato Grosso do Sul | 19% | Exemplo de entrada |
| Alíquota interestadual de São Paulo (conforme o curso) | 7% | Exemplo de entrada |
| Complemento cobrado na entrada | 12% (19% − 7%) | Cálculo sobre os números citados |
| DAS do Simples com ICMS-ST já recolhido | 4% → 2,64% | Guia do Simples |
| ST quando você é o primeiro da cadeia | 15%, 25%, 35%, até 40% | Varia por produto |
| Estados com cobrança na entrada | MS, AL, RO e Amazonas (citado com dúvida) | Sob o nome de antecipação tributária |
| Prazo estimado para o fim do ICMS/ST | 2 a 3 anos | Reforma tributária |
| Tempo para descobrir o ST de um produto | 4–5 h (leigo); 5–10 min (contador) | Argumento para delegar |

### Erros e alertas
- Achar que, por pagar o DAS, o Simples/MEI está livre do DIFAL — o STF decidiu o contrário.
- Ignorar a cobrança na entrada nos estados que a praticam (MS, AL, RO e, segundo o curso, AM).
- Vender produto isento (cesta básica) e pagar imposto que não é devido.
- Comprar fora do estado um produto que é ST no seu estado e ser cobrado como primeiro da cadeia.
- Assumir que a lista de ST é igual em todos os estados.
- Tratar ST como tema simples: deve ser conferido na legislação estadual, produto por produto.

> ⚠️ **Observação:** o curso afirma que, com a reforma tributária, o ICMS vai acabar, a guerra fiscal entre estados termina e São Paulo já começa a retirar vários produtos do ST, com prazo de 2 a 3 anos para a transição. A fala sobre "meio do ano que vem" é relativa e não traz ano explícito.

---

## Aula 14.3 — Balanço Patrimonial
<!-- fonte: Aula 14.3 -->

**Resumo:** Explica por que o balanço patrimonial é exigido na licitação (comprovar aptidão financeira), o que vem no pacote que os órgãos chamam de "balanço", como os índices são lidos, as duas formas de registro (SPED e Junta Comercial), o balanço de abertura para empresas novas, o tratamento do MEI e prazos e custos de mercado.

### Para que serve o balanço
- **Na licitação:** comprovar a **aptidão financeira** da empresa. Em um processo de R$ 1 milhão, o governo quer saber se a empresa tem condição de arcar com o contrato até o fim — no caso de uma obra, se ela não vai parar no meio.
- **Na gestão:** mostrar caixa no fim de cada exercício (2024 × 2025), evolução patrimonial, aumento ou redução de dívidas.
- A maioria dos pregoeiros não tem conhecimento para analisar um balanço de fato — mas é preciso ter um bom balanço, porque não se sabe quando se encontrará um pregoeiro que saiba.

### O que o edital exige — o "pacote" do balanço
O balanço é, na prática, um conjunto de documentos:
| Documento | O que é |
|---|---|
| Termo de abertura e encerramento | Na verdade, dois documentos que declaram o período do balanço — de 1º de janeiro a 31 de dezembro do exercício |
| Balanço patrimonial | Retrato da empresa em 31/12 do exercício: o que tem, o que deve, lucro acumulado |
| DRE | Demonstrativo de resultado: receita bruta, deduções, receita líquida, custos, despesas e lucro líquido |
| Índices | Cálculos feitos sobre o balanço para medir a situação patrimonial |
| Recibo | Todo balanço registrado precisa de recibo |

**DRE em detalhe:**
- **Receita bruta total:** quanto a empresa faturou.
- **Deduções:** impostos, taxa de maquininha de cartão, devoluções de mercadoria e afins.
- **Receita líquida:** o que sobra após as deduções.
- **Custos e despesas.**
- **Lucro líquido.**
- Serve para identificar onde o dinheiro está indo (sistema, imposto, custo, aluguel) e evitar retirar da empresa mais do que se pode. O curso recomenda acompanhar **mensalmente**, não só anualmente.

### Índices
- Os índices são a forma que o governo encontrou de medir se a empresa está apta a participar do processo.
- Leitura central: a empresa **não pode ter mais passivos do que ativos** — mais obrigações do que direitos, mais dívidas do que recebíveis.
- Com base no balanço, o órgão vê a situação patrimonial real: se há lucro, se há endividamento e em que grau; se a empresa pode participar ou se precisa de **garantia de terceiro** (um investidor, um seguro).
- **Prejuízo não significa índice ruim.** Para os índices ficarem ruins a ponto de impedir a participação, a empresa precisa ter muito mais dívidas do que ativos (caixa, estoque e recebíveis). Exemplo do curso: prejuízo de **R$ 3 mil** com capital de **R$ 100 mil** — não há problema algum.

> ⚠️ **Observação:** o curso explica o conceito dos índices (passivo × ativo), mas não nomeia fórmulas nem índices específicos (liquidez, endividamento etc.).

### Como conseguir e registrar o balanço
Duas formas de registro, com os mesmos documentos básicos:
1. **SPED** — escrituração digital, o "balanço digital" feito diretamente no site da Receita Federal. Exige o **recibo do SPED**.
2. **Junta Comercial** — exige uma **chancela no rodapé**, informando que a Junta registrou o balanço sob determinado número.

**Quem pode fazer:** é competência do contador, que precisa assinar. Não serve um parente formado em Ciências Contábeis sem registro no conselho — tem de ser **contador registrado no conselho de contabilidade**.

**Rotina contábil:** os registros devem ser feitos **dentro do mês seguinte** ao movimento, para o balanço não ficar "furado" — com movimentação faltando ou sobrando.

> **Atenção:** balanço sem recibo (SPED) ou sem chancela (Junta Comercial) é ponto de desclassificação — inclusive do concorrente.

### Balanço de abertura — empresa aberta no ano
- O balanço patrimonial é encerrado em **31/12** do ano a que se refere. Quem abriu a empresa no próprio ano (por exemplo, em 2025) ainda não tem esse fechamento.
- Para essas empresas existe o **balanço de abertura**. Quem abriu em 2024 já faz o balanço normal.
- "Minha empresa não teve movimento nenhum" não existe: sempre há alguma movimentação — o contador para mantê-la ativa, uma multa, uma guia de imposto paga.
- **MEI no balanço de abertura:** na maioria dos estados, o MEI não consegue registrar o balanço nem no SPED nem na Junta Comercial. Orientação do curso: enviar o balanço de abertura acompanhado de um **print da tela da Junta Comercial** informando que não registra balanço para MEI.

### Quando o balanço é dispensado
- Nem todo processo pede balanço. Processos menores, geralmente, não pedem.
- Estimativa do curso: cerca de **60% dos processos** pedem balanço patrimonial.
- **MEI:** a legislação diz que o MEI não tem obrigatoriedade de fazer balanço. Porém, a **Lei 14.133** permite solicitar qualquer documentação de qualquer empresa, desde que imprescindível ao processo — inclusive o balanço de um MEI.
- Sem balanço, é possível participar — mas se perde acesso a vários processos, justamente os maiores e de menor concorrência, porque quem está começando dificilmente investe em balanço.

### Uso competitivo do balanço
- Pregoeiros usam balanço patrimonial, atestado de capacidade técnica e outros documentos para "limpar a licitação" de quem está começando e restringir o mercado a quem já tem histórico.
- Quando um concorrente MEI alega no chat que não tem balanço porque é MEI, o curso aponta que uma defesa rápida permite desclassificá-lo.
- Da mesma forma, balanço sem recibo ou sem chancela da Junta serve para desclassificar concorrentes.

### Custo e prazo
- Empresas em geral cobram em torno de **um mês** para fazer um balanço patrimonial.
- A contabilidade parceira do curso tem média de **aproximadamente uma semana ou menos**; o balanço de abertura às vezes sai no mesmo dia.
- O curso não informa preço e enquadra o balanço como **investimento, não custo** — o mesmo raciocínio de um robô de lance ou de uma ferramenta de busca de processos.

> **Dica de ouro:** "não tem condição de você viver de licitação e abrir mão de participar de 60% pelo menos dos processos." O balanço é o que abre os processos maiores e menos concorridos.

> **Dica:** mantenha a contabilidade em comunicação próxima e com registros do mês seguinte ao movimento — é isso que evita o balanço furado e a desclassificação.

### Números, prazos e limites citados
| Item | Valor | Contexto |
|---|---|---|
| Processos que pedem balanço | ~60% | Estimativa do curso |
| Encerramento do exercício | 31/12 | Data do retrato patrimonial |
| Período do termo de abertura e encerramento | 1º/1 a 31/12 | Exercício do balanço |
| Prazo de mercado para fazer balanço | ~1 mês | Média das empresas |
| Prazo da contabilidade parceira | ~1 semana ou menos | Balanço de abertura às vezes no mesmo dia |
| Exemplo de prejuízo que não quebra índice | Prejuízo de R$ 3 mil com capital de R$ 100 mil | Segue participando normalmente |
| Registro contábil | Até o mês seguinte à movimentação | Evita balanço "furado" |
| Lei citada | 14.133 | Permite exigir qualquer documento imprescindível, inclusive de MEI |

### Erros e alertas
- Abrir mão do balanço e perder os ~60% de processos que o exigem.
- Achar que prejuízo no ano elimina a empresa da licitação.
- Achar que o MEI nunca precisará de balanço — a Lei 14.133 permite exigi-lo.
- Apresentar balanço sem recibo do SPED ou sem chancela da Junta Comercial.
- Contratar "contador" sem registro no conselho.
- Deixar a escrituração atrasada e apresentar balanço furado.
- Não anexar o print da Junta Comercial no caso de MEI com balanço de abertura.
- Não acompanhar a DRE mensalmente e só descobrir os problemas no fechamento.

---

## Aula 14.4 — Triangulação de Nota
<!-- fonte: Aula 14.4 -->

**Resumo:** Explica a operação triangular — fornecedor, você e cliente — em que o fornecedor entrega direto no órgão, sem passar a mercadoria pelas suas mãos, e detalha as três notas necessárias: a nota de revenda, a nota de venda à ordem e a nota de simples remessa. Também trata da resistência do mercado, dos riscos fiscais e de como pedir a operação ao fornecedor.

### O que é a triangulação de nota
É uma **operação triangular** com três pontas: **seu fornecedor, você e seu cliente**.
1. Você compra do fornecedor.
2. O fornecedor emite a nota de venda para você — que, para você, é a nota de compra —, mas **não envia a mercadoria**.
3. Você pede que ele entregue a mercadoria **direto no órgão**.
4. O fornecedor emite uma **nota de simples remessa** para o órgão, sem valor fiscal, apenas para transitar com a mercadoria.
5. Você emite a **nota de venda** para o órgão — a nota **à ordem**.

Também é chamada de **operação à ordem** ou **venda à ordem**, porque você vende e **ordena** que o fornecedor entregue no seu cliente.

### Por que a maioria das empresas não faz
- Muitos **golpes** em outros períodos geraram desconfiança no mercado.
- Vendedores não são capacitados a emitir nota nem conhecem a operação triangular; muitos são representantes autônomos, não trabalham na empresa que vendem.
- Esses vendedores têm dificuldade de repassar ao fiscal da própria empresa o que precisa ser feito.
- Por praticidade, a empresa acaba não fazendo ou nunca fazendo.

> ⚠️ **Observação:** o curso descreve o fluxo e a resistência do mercado, mas não lista vantagens comerciais da triangulação nem cita base legal específica.

### Passo a passo da operação
1. **Fornecedor → você: nota de venda (nota de revenda).**
   - Toda mercadoria comprada para revenda precisa de nota fiscal; comprar sem nota para revender é crime, tipificado no Código Penal.
   - Pode ser uma nota normal, **modelo 55**, a nota de revenda; não precisa de campo específico.
   - Basta comprovar a **entrada** da mercadoria na sua empresa. É o passo mais simples e todas as empresas fazem.
2. **Você → órgão: nota de venda à ordem.**
   - Para empresas que **não são MEI**: CFOP **5120** (mesmo estado) ou **6120** (fora do estado), a "famosa venda à ordem".
   - Para **MEI**: segundo o curso, o governo federal retirou do MEI a possibilidade de emitir a nota de venda à ordem; muitas vezes a operação é feita com **nota normal de venda**, usando CFOP **5102** (mesmo estado) ou **6102** (fora do estado).
3. **Fornecedor → órgão: nota de simples remessa.**
   - Não tem valor fiscal; serve apenas para o trânsito da mercadoria.
   - Significa: "essa mercadoria eu vendi, não tenho mais nada a ver com ela, só vou entregar porque o cliente pediu".
   - É a nota mais complexa: precisa **referenciar e incluir os dados da sua nota fiscal de venda** — uma cópia da sua nota acompanha a simples remessa. Assim, quando o fornecedor entrega no órgão, a simples remessa já leva a sua nota junto, e não é preciso encaminhá-la por e-mail.
   - Ainda assim, o curso recomenda **enviar também por e-mail**, porque documento físico em órgão sem protocolo costuma dar problema.

**Fechamento do triângulo:** o fornecedor emite **duas notas** (uma para você e uma simples remessa para o órgão); você emite **uma nota** (venda à ordem para o órgão).

### Como pedir ao fornecedor
- **Não pergunte** "vocês fazem triangulação de nota?" — a pergunta assusta o vendedor, que tende a responder não de imediato.
- **Pergunte:** "vou comprar mercadoria com vocês; vocês conseguem entregar direto no órgão para mim? O órgão é de outro estado."
- Não há garantia: a grande maioria das empresas não faz.
- A **transportadora** também precisa aceitar — é ela que forma o triângulo, movimentando as três pontas. Poucas transportadoras fazem a operação hoje.
- **Dica:** transportadoras menores geralmente aceitam; as maiores não precisam disso para ter clientes e evitam a dor de cabeça.

### Riscos fiscais e legalidade
- A operação é descrita como um fluxo comercial legítimo, com as três notas cumprindo papéis definidos.
- **Comprar sem nota fiscal para revender é crime**, tipificado no Código Penal — sem nota, não há operação.
- A nota de simples remessa **não tem valor fiscal**: serve apenas para transitar com a mercadoria e deve referenciar a nota de venda.
- O histórico de **golpes** é a razão apontada para a resistência das empresas e transportadoras.
- Para o **MEI**, a venda à ordem não está disponível segundo o curso; a saída é a nota normal de venda com CFOP 5102/6102.

> ⚠️ **Observação:** o curso não cita artigo de lei, requisito legal ou jurisprudência sobre triangulação; a advertência registrada é a de que comprar sem nota para revender é crime e a de que o mercado reage mal por causa de golpes anteriores.

### Números e códigos citados
| Item | Valor | Contexto |
|---|---|---|
| Pontas da operação | 3 | Fornecedor, você e cliente |
| Notas emitidas pelo fornecedor | 2 | Venda para você + simples remessa ao órgão |
| Notas emitidas por você | 1 | Venda à ordem ao órgão |
| Nota de revenda | Modelo 55 | Comprova a entrada da mercadoria |
| CFOP da venda à ordem (não MEI) | 5120 (mesmo estado) / 6120 (fora) | Nota ao órgão |
| CFOP do MEI em nota normal | 5102 (mesmo estado) / 6102 (fora) | Alternativa à venda à ordem |
| Valor fiscal da simples remessa | Nenhum | Só transita com a mercadoria |

### Erros e alertas
- Comprar mercadoria sem nota fiscal para revender — crime.
- Emitir a nota ao órgão sem a simples remessa referenciando a sua nota.
- Não confirmar se a transportadora aceita a operação triangular.
- Abordar o vendedor com o termo "triangulação de nota" e ouvir "não" por susto.
- Assumir que a operação é rotina: a maioria das empresas e das transportadoras não faz.
- MEI tentar emitir venda à ordem, que não está disponível para o regime segundo o curso.
- Deixar de enviar a documentação também por e-mail, além da via física.

---

## Glossário do módulo
| Termo | Como o curso usa |
|---|---|
| NFe | Nota fiscal eletrônica, modelo 55; mesmo fluxo para MEI, ME e EPP |
| Certificado digital | Assinatura eletrônica obrigatória para emitir nota, assinar propostas e acessar portais |
| Emissor do SEBRAE | Sistema gratuito usado para emitir a NFe |
| Ambiente de produção | Ambiente válido de emissão; o oposto de homologação/teste, onde a nota não tem valor |
| Inscrição estadual | Condição para emitir nota fiscal de mercadoria |
| Inscrição municipal | Usada para nota de serviço, fora do escopo da aula |
| Contribuinte / não contribuinte | Classificação do cliente em relação ao ICMS, definida no cadastro |
| CFOP | Código que define a operação da nota (venda, transferência, devolução, ST, monofásico) |
| NCM | Código do produto; base dos benefícios tributários |
| CST | Campo fiscal preenchido automaticamente pelo sistema |
| Empenho | Número informado nas observações da nota para agilizar o recebimento |
| DIFAL | Diferença entre a alíquota interna do estado de destino e a alíquota interestadual |
| Alíquota interna / externa | Tributação dentro do estado / na venda para outro estado |
| Antecipação tributária | Nome dado ao DIFAL cobrado na entrada em alguns estados |
| Substituição Tributária (ST) | Recolhimento do ICMS da cadeia inteira concentrado na indústria |
| Primeiro da cadeia | Quem introduz o produto ST no estado e é cobrado como se fosse a indústria |
| DAS | Guia do Simples Nacional e do MEI, onde o ICMS é recolhido |
| Balanço patrimonial | Retrato da empresa em 31/12, usado para comprovar aptidão financeira |
| DRE | Demonstrativo de resultado: receita, deduções, custos, despesas e lucro |
| Termo de abertura e encerramento | Documentos que declaram o período do balanço |
| Índices | Cálculos sobre o balanço para medir a situação patrimonial |
| SPED | Escrituração digital; balanço registrado no site da Receita Federal, com recibo |
| Junta Comercial | Registro alternativo do balanço, com chancela no rodapé |
| Balanço de abertura | Balanço de empresa aberta no próprio exercício, antes de 31/12 |
| Nota de revenda | Nota do fornecedor para você, modelo 55, que comprova a entrada |
| Venda à ordem | Nota sua para o órgão, ordenando a entrega pelo fornecedor |
| Nota de simples remessa | Nota sem valor fiscal do fornecedor ao órgão, para trânsito da mercadoria |
| Triangulação de nota | Operação triangular fornecedor → você → órgão, com entrega direta |

---

## Cheat sheet do módulo
| Se você precisa... | Regra prática | Detalhe |
|---|---|---|
| Emitir a primeira NFe ao governo | Certificado digital + emissor + cadastro da empresa | Não há emissão por procuração nem sistema do governo |
| Saber se a nota tem validade | Conferir o ambiente antes de emitir | Produção; em homologação, até 100 notas não valem nada |
| Emitir sem perder benefício | Acertar o NCM | NCM errado em produto ST (ex.: telha) faz pagar imposto cheio |
| Escolher o CFOP de revenda | 6102 genérico na venda de terceiros | Quem fabrica usa CFOP diferente |
| Vender a um órgão de outro estado | Venda fora do estado + CFOP correto | O sistema restringe as opções conforme a UF |
| Acertar o cliente | CNPJ + consultar + contribuinte/não contribuinte | Órgãos costumam ser consumidor final; conferir o endereço |
| Receber mais rápido | Empenho + dados bancários nas observações | Recomendação repetida do curso |
| Calcular venda interestadual | DIFAL = alíquota interna do destino − interestadual | Exemplo: 20% − 12% = 8% |
| Saber se paga na entrada | Verificar a regra do seu estado | MS, AL, RO e, segundo o curso, AM cobram antecipação |
| Evitar prejuízo com ST | Verificar se o produto é ST no seu estado | Se você é o primeiro da cadeia, a ST de 15% a 40% é cobrada de você |
| Aproveitar benefício de ST | Comprar e vender na mesma cadeia/estado conveniado | DAS pode cair de 4% para 2,64% |
| Descobrir o ST de um produto | Legislação estadual ou contabilidade | Leigo leva 4–5 h; contador, 5–10 min |
| Passar na habilitação financeira | Balanço completo: termo, balanço, DRE, índices e recibo | ~60% dos processos pedem balanço |
| Empresa aberta neste ano | Balanço de abertura | Balanço normal só fecha em 31/12 |
| MEI sem registro na Junta | Enviar balanço + print da Junta | A maioria dos estados não registra balanço de MEI |
| MEI sem balanço | A Lei 14.133 permite exigir mesmo do MEI | Concorrente MEI pode ser desclassificado com defesa rápida |
| Contratar quem faz o balanço | Somente contador registrado no conselho | Parente formado sem registro não serve |
| Entregar direto no órgão | Triangulação com 3 notas | Fornecedor emite 2, você emite 1 |
| Pedir a triangulação | "Consegue entregar direto no órgão?" | Não usar o termo "triangulação" com o vendedor |
| Fechar a triangulação | Simples remessa com cópia da sua nota | Enviar também por e-mail |
| Escolher transportadora | Preferir as menores | As grandes evitam a operação |
