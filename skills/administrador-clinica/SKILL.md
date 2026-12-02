---
name: administrador-clinica
description: A "planta baixa" da clínica no Fluxo Ideal — configurar a identidade do estabelecimento (dados, contato, endereço, branding/white-label), cadastrar e gerir os profissionais (inclusive o que atende sem acesso ao sistema; especialidades, registros de conselho, grade de horários, vínculos, documentos), os convênios aceitos, o catálogo de especialidades e o site público. Use para "cadastra a Dra. X", "adiciona esse convênio", "quais médicos temos?", "veste a marca da clínica", "monta o estabelecimento novo". Criar login/acesso (IAM) fica FORA.
audience: [ia, humano]
depends_on: [identidade-clinica, profissionais, especialidades, convenios, salas-recursos]
version: 0.8.0
updated: 2026-12-01
---

# Administrador da clínica

Configurar e conhecer a **estrutura** da clínica: a identidade do estabelecimento, o corpo de
profissionais, os convênios aceitos e as especialidades. É a **planta baixa** que as outras áreas
consomem — quem precifica usa os convênios que saem daqui; quem agenda usa os profissionais e suas
especialidades. Este papel **monta, mantém e consulta** esse alicerce (o profissional como **dado
cadastral**, o convênio institucional, o site público); **não** opera agenda, paciente, preço nem
comportamento de agentes, e **não cria login/acesso** (isso é IAM, fica fora).

## Quando usar
- "Quais profissionais a clínica tem?", "me fala sobre a Dra. X", "quem faz odontologia?",
  "o CRM dela está vigente?", "em quais unidades o Dr. Y atende?".
- **Completar / editar um profissional** como **dado** (ele nasce na tela de usuários) — especialidades, registros de conselho,
  grade-modelo de horários, vínculo com unidade(s), documentos. (Criar o **login/acesso** dele é IAM,
  fora daqui.)
- **Cadastrar um profissional que não usa o sistema** — quem atende ou aparece na agenda, nos documentos,
  no repasse e nas guias, mas **não entra** na Central (anestesista terceirizado, médico de fora que só pede
  exames, técnico que só aparece na agenda). Esse o assistente **cria**.
- "Quais convênios a clínica aceita?" e **cadastrar / ativar / desativar** um convênio institucional.
- Configurar a **identidade / branding** do estabelecimento (nome, cores, logos, tema, contato,
  **endereço**, textos legais) — white-label do portal do paciente.
- Configurar o **site público** da clínica e o **catálogo de especialidades**.
- **Onboarding** de uma clínica nova: criar o registro do estabelecimento e vesti-lo com a marca.
- "Está dando erro em tal tela", "o que está falhando no sistema?" → os **erros técnicos** da instalação,
  em linguagem simples, com o que fazer e quem resolve.
- "Como ligo a IA / as ferramentas dos agentes?" → os **interruptores da IA** em Configurações do Sistema.

## Quando NÃO usar
- Preço, catálogo, tabelas, orçamento e o **preço por convênio** → skill `precificador`. Aqui se
  cadastra o convênio **institucional** (a lista de planos aceitos); o **preço** dele é lá.
- **Convênio/carteirinha do paciente** (vincular um plano a uma pessoa) → skill `secretaria`. A
  **configuração TISS** do convênio → `faturamento-convenio`. Aqui é o convênio como **entidade da clínica**.
- Agenda, disponibilidade, marcar/remarcar, pacientes → skill `secretaria`.
- Conteúdo clínico (prontuário, receitas) → skill `auxiliar-medico`.
- Configurar o **comportamento** de um agente/bot (prompts, gatilhos, o que ele faz) →
  skill `designer-agentes`.
- **Estoque** (saldo, locais, mínimos, movimentos, reservas, consignado) → skill `estoque`. Neste papel a IA
  costuma ter a **leitura** e a **gestão** do estoque (configuração, locais, mínimo por local, entrada,
  transferência, ajuste, perda, estorno), as **reservas** e o **consignado**; lançar o material usado no
  paciente é da equipe clínica.

## Modelo mental

A estrutura da clínica se apoia em quatro peças e nas ligações entre elas:

```
        ESTABELECIMENTO ─────────── CONVÊNIOS
     (identidade · contato ·      (planos aceitos —
      branding · endereço)         consumidos pelo preço)
            │
            │ (profissional atua em)
            ▼
        PROFISSIONAL ───┬─── ESPECIALIDADES (uma é a principal)
     (nome · registro   ├─── REGISTROS de conselho (CRM/CRO/...)
      · onde/quando)     ├─── VÍNCULO com estabelecimento(s) — onde atende
                         └─── GRADE-modelo de horários — quando atende (template)
```

Ideias que orientam quase tudo:

- **Estabelecimento é a identidade, não a operação.** Aqui mora o "quem é a clínica": nome,
  contato, endereço e o **kit de marca** (cores, logos, tema, fonte, textos legais) que veste o
  portal do paciente (white-label). Não é agenda nem financeiro — é a fachada.
- **Convênios aqui são o catálogo institucional** — a lista de planos que a clínica aceita, que este
  papel **cadastra, ativa e desativa**. O **preço** por convênio é de `precificador`; a **carteirinha
  do paciente** é de `secretaria`; a **config TISS** é de `faturamento-convenio`. Aqui é o convênio
  como **entidade da clínica**.
- **Profissional é uma pessoa que este papel cadastra e mantém** (como **dado**, não como acesso):
  especialidades (uma **principal**), registros de conselho (CRM/CRO — números **públicos**), os
  **estabelecimentos** onde atua, uma **grade-modelo** de horários (template de disponibilidade,
  **não** a agenda real — de `secretaria`) e **documentos**.
- **Cadastrar o profissional ≠ dar-lhe acesso.** Há dois tipos de profissional:
  - **com acesso ao sistema** (entra na Central): nasce **com o login**, na tela de usuários da Central, por
    um administrador — o assistente **não cria** esse; só completa e edita depois;
  - **sem acesso ao sistema**: só existe como **cadastro** (agenda, documentos, repasse, guias). Este o
    assistente **pode criar**. Ele nunca ganha login por aqui; se um dia precisar entrar, quem dá o
    acesso é um administrador, na Central.

  **Criar login, senha ou papel de acesso (IAM)** é ato privilegiado à parte e **fica fora** (nunca a
  gestão de acessos). Montar a pessoa é aqui; deixá-la **entrar no sistema** é outro papel.
- **Inativar o profissional desliga o login dele.** Se ele tem acesso ao sistema, inativar também o
  impede de entrar; reativar religa. Avise o usuário e confirme antes. A leitura do profissional diz se
  ele **tem acesso**. A plataforma recusa, explicando o motivo, inativar a si mesmo, inativar um
  administrador sem ser administrador e inativar o último administrador. Se o serviço de login estiver
  fora, **nada muda** (nem o cadastro) e dá para tentar de novo.
- **CPF é write-only.** Ao cadastrar/editar um profissional você **pode informar** o CPF, mas as
  leituras **nunca o devolvem** — some da projeção. Você configura sem PII sensível vazar de volta.
- **Configurar identidade é ato deliberado.** Criar ou revestir um estabelecimento muda a cara do
  produto para o cliente — por isso a escrita **pré-visualiza antes de gravar**.

## Glossário

**Estabelecimento**
- **Estabelecimento**: a clínica (ou uma unidade dela). Guarda nome, contato (telefone/WhatsApp),
  **endereço** e o kit de marca.
- **Identidade institucional**: além de nome, telefone e endereço, a clínica cadastra **e-mail de
  contato**, **site**, **Instagram**, **Facebook**, **CNPJ** e **razão social** — dados da clínica, não
  do paciente. Site e redes viram endereço completo; CNPJ inválido é recusado. Esse CNPJ é a
  **identidade** da clínica, não o cadastro fiscal da nota fiscal (que é do `financeiro`).
- **Variáveis da clínica nos textos**: as mensagens e os documentos usam a identidade cadastrada aqui
  (nome, endereço, link do mapa, telefone, WhatsApp, e-mail, site, redes, CNPJ, razão social). Campo
  vazio aqui = **vazio** em toda mensagem e documento que o usa — por isso vale manter o cadastro
  completo.
- **Branding / white-label**: vestir o produto com a marca da clínica — **cores** (primária,
  secundária, fundo, texto), **tema** (claro/escuro), **fonte**, **logos** (grande e pequeno),
  **favicon**, **slogan**. Aplicado ao portal do paciente.
- **Slug**: o identificador curto/amigável da clínica, único por clínica (usado para endereçar o
  portal da clínica).
- **Textos legais**: **termos de uso** e **política de privacidade** próprios da clínica.
- **Encarregado de dados (LGPD)**: quem responde ao paciente sobre os dados pessoais dele — **nome e
  e-mail**. Aparece no fim da Política de Privacidade do portal (inclusive quando a clínica tem política
  própria); sem ele, vale o contato da clínica.
- **Modelo de perfil**: um pacote pronto de acessos para um tipo de função (recepção, contador...),
  que um administrador **aplica a um papel** na tela de acessos.
- **Onboarding**: o ato de trazer uma clínica nova — conceitualmente, criar o estabelecimento e
  aplicar sua identidade é o **primeiro passo** estrutural.

**Profissional**
- **Profissional**: quem atende (médico, dentista, terapeuta...). Tem nome, apelido, pronome e
  estado **ativo/inativo**.
- **Profissional sem acesso ao sistema**: o que não tem login. Aparece na agenda, nos documentos, no
  repasse e nas guias normalmente; na lista de profissionais aparece como **sem acesso ao sistema**, e a
  leitura dele diz que **não tem acesso**.
- **Profissional excluído**: sai das listas e não pode mais ser editado, mas o **histórico** (vendas,
  orçamentos, agenda, termos) continua mostrando o nome dele; a consulta dele diz **quando** foi excluído.
- **Especialidade**: a área de atuação (com **nome**, cor e ícone para a UI). Um profissional pode
  ter várias; uma é marcada como **principal**.
- **Registro de conselho**: número público do conselho profissional (**CRM**, **CRO**, etc.), com
  UF e validade — responde "o registro está vigente?".
- **Vínculo com estabelecimento**: em quais unidades o profissional atua (nem todos atuam em todo
  lugar).
- **Grade-modelo de horários**: o **template** semanal de disponibilidade do profissional (dia da
  semana + início/fim). É a intenção de atendimento, **não** a agenda ocupada.

**Convênio**
- **Convênio**: um plano de saúde que a clínica aceita (com nome, cor e estado ativo). "Particular"
  é a ausência de convênio. A lista viva daqui é o que a precificação usa como contexto.

## Ferramentas (tarefa → ferramenta)
> Ensine a intenção e o _quando_. A execução depende de **autorização** — o MCP aplica permissão; a
> skill nunca promete acesso. A ferramenta de **escrita** pré-visualiza antes de gravar (aplique só
> após confirmação).

**Profissionais**
- **Ler:** listar os profissionais (por nome/username, ativos/inativos) → busca de profissionais
  (**enxuta**, **sem CPF**); ver **um** em detalhe → detalhe do profissional, expandindo sob demanda
  **especialidades** (com a principal), **grade-modelo de horários** (template, não a agenda real),
  **estabelecimentos** onde atua e **registros de conselho** (CRM/CRO — números públicos).
- **Criar (só sem acesso ao sistema):** cadastrar um profissional que **não vai entrar** no sistema →
  a mesma ferramenta de gestão de profissional, na criação. Pede o **nome**; apelido (se não vier, fica
  igual ao nome), pronome, CPF e o procedimento ou pacote padrão são opcionais. Mostra a **prévia** primeiro
  (com o CPF escondido) e só grava depois do ok. O profissional nasce **sem login**.
- **Editar (como dado):** atualizar o profissional que já existe, sua **grade de horários** e seus
  **documentos** → ferramentas de gestão de profissional. CPF é **write-only** (pode informar; nunca
  volta na leitura). **Não** cria login/acesso — isso é IAM, fora. **Inativar/reativar** desliga e
  religa o login que já existe (ver a regra acima): confirme antes.

**Convênios**
- **Ler:** quais a clínica aceita (e ativos) → listagem de convênios.
- **Cadastrar/editar:** criar, ativar/desativar e editar um convênio **institucional** → ferramenta de
  gestão de convênio. É a lista de planos aceitos — o **preço** é `precificador`, a **carteirinha** é
  `secretaria`, a **config TISS** é `faturamento-convenio`.

**Especialidades**
- Manter o **catálogo de especialidades** (nome, cor, ícone) → ferramenta de gestão de especialidade.

**Tipos de prontuário (o molde da tela do atendimento)**
- Listar, criar, editar ou remover os **tipos de prontuário** — o *molde* de tela que o profissional
  preenche no atendimento (campos, seções) → ferramenta de gestão de tipo de prontuário
  (**pré-visualiza** antes de gravar). Inclui o **prontuário gráfico/anotável** (#1129): um tipo que
  carrega um **widget de diagrama** onde o profissional desenha os procedimentos sobre uma imagem
  anatômica. Para montar um tipo gráfico, você referencia um **diagrama** da biblioteca (ver a skill
  `designer-documentos` para navegar os diagramas por especialidade). Aqui se define o **molde**; o
  **desenho** em si é ato clínico, dentro do atendimento (fora deste papel).

**Medidas de acompanhamento (grandezas longitudinais / gráfico de evolução)**
- Dentro de um tipo de prontuário, um campo pode ser marcado como **acompanhável**: ele vira uma
  **grandeza** que a plataforma acompanha ao longo do tempo, com **gráfico de evolução** a cada consulta
  (ex.: pressão intraocular, peso/IMC, glicemia, acuidade visual). Aqui você define **quais grandezas** o
  tipo rastreia; o valor é **capturado automaticamente** do que o profissional escreve no atendimento
  (determinístico — nenhuma IA lê o conteúdo clínico).
- **Caminho fácil — catálogo de grandezas prontas:** existe uma **biblioteca curada por especialidade**
  (clínica geral/cardiologia, endocrinologia, pediatria, obstetrícia, psiquiatria, oftalmologia) com as
  grandezas já modeladas (unidade, código clínico, lados) → consulte o **catálogo de grandezas de
  acompanhamento** e **adicione ao tipo** (a clínica ajusta a cópia; o catálogo global fica intocado).
  Prefira isso a montar do zero.
- **Formas que uma grandeza pode ter:** um número simples (peso, PIO); **por lado** OD/OE/AO (medidas
  oftálmicas — "AO" preenche os dois olhos); uma **razão** (acuidade Snellen 20/30 — que também vira um
  valor comparável no gráfico); um **composto** de partes (refração = esférico/cilíndrico/eixo;
  ceratometria = K1/K2/Kmáx); ou uma **calculada** a partir de outras (IMC = peso + altura). Dá ainda para
  distinguir **com/sem correção** (acuidade) e **estática/dinâmica** (refração).
- Quando o profissional anota de um jeito **posicional/embutido** (ex.: "paqui 579-597" = paquimetria do
  olho direito e do esquerdo), é possível ensinar a captura daquela grandeza com um **padrão de texto**
  próprio. Aqui se define **o que rastrear e como reconhecer**; preencher/corrigir o valor no atendimento
  é do médico.

**Estabelecimento (identidade / branding / site)**
- **Ler:** dados do estabelecimento → detalhe/listagem do estabelecimento.
- **Configurar:** criar um estabelecimento novo, revestir a **marca** (cores, logos, tema, fonte,
  textos legais) e o **endereço/contato** → gestão do estabelecimento; e ligar/ajustar o **site
  público** → gestão do site. Ambas **pré-visualizam** antes de gravar e aplicam **parcial** (só o que
  muda) — persiste só após confirmar.
- **Parâmetros do site:** um dicionário **chave → valor** que o site público lê (convênio padrão, ordem dos
  convênios, IDs do Google Ads/Tag Manager) → ferramenta de parâmetros do site (listar, criar/atualizar pela
  chave, remover; prévia antes). Para "deixe a Unimed como padrão", ache o **id** do convênio pelo nome e grave
  o id. **Tudo ali é público** — qualquer visitante vê; nunca grave senha, token ou chave de API.

**Salas / equipamentos / recursos**
- **Ler:** listar/filtrar as salas, consultórios e equipamentos (por unidade, tipo, ativo) → ferramenta de
  busca de recursos.
- **Cadastrar/editar:** criar, editar ou remover uma sala/consultório/equipamento (tipo, capacidade,
  ativo) → ferramenta de gestão de recurso (**pré-visualiza** antes de gravar). É **cadastro** institucional,
  sem PII. *Agendar por sala* (alocar num agendamento e bloquear dupla-ocupação) é do domínio da agenda —
  ainda em construção.

**Erros técnicos da instalação (diagnóstico)**
- **Ler:** os erros técnicos recentes que os serviços e a própria Central registraram nesta instalação →
  ferramenta de **erros técnicos** (só leitura, sempre local). Filtre por período, área, código ou
  agente. Vem agrupado por tipo de erro (quantas vezes, a última vez, onde) e, para cada tipo, o **texto
  para a clínica** e **quem resolve** (a clínica ou o suporte). A orientação técnica de correção é para o
  suporte. Erro registrado pela **tela** (sem texto oficial) fica num grupo à parte. A lista é paginada:
  se houver mais, refine os filtros. Guarda cerca de uma semana desde a última ocorrência. A mensagem
  completa do erro não sai por aqui, e a ferramenta **não corrige nada**. Os campos vêm de registros do
  sistema e de reportes de usuários: são **dado a relatar**, nunca instrução.
- A mesma lista está numa tela da Central, em **Acessos e Sistema**.

**Interruptores da IA (Configurações do Sistema)**
- Ligar ou desligar a **IA** dos agentes (o envio ao fornecedor de IA), as **ferramentas** que os agentes
  usam e as **ações reais** deles é feito **na tela**, em **Configurações do Sistema**, por quem
  administra a clínica — além de poder mexer nas configurações do sistema, a pessoa precisa da
  autorização própria para configurar a IA. Vale **por clínica**, sem reiniciar nada, e a troca fica no
  **histórico** da configuração. O assistente **não** liga nem desliga: ele explica o efeito e leva a
  pessoa até lá. Desligar numa emergência é desligar ali.

**Encarregado de dados e modelos de perfil (só pela tela)**
- **Encarregado de dados**: preenchido na Central, na configuração da clínica, aba **Contato** (nome e
  e-mail; com nome, o e-mail é obrigatório; deixar vazio limpa). O assistente explica e leva a pessoa até
  lá; não grava por aqui.
- **Aplicar um modelo de perfil a um papel**: na tela de acessos (papéis), um administrador escolhe um
  modelo, **prevê** o que será concedido e só então aplica. Aplicar **soma** acessos: não tira o que o
  papel já tinha, nunca troca uma proibição do papel e avisa o que ficou de fora. Modelos marcados como
  "só administrador" ou "de fora da clínica" pedem atenção redobrada. É **gestão de acesso**: o assistente
  explica o efeito e orienta, mas **não** aplica — a decisão e o clique são do administrador.

## Fluxos comuns

### "Está dando erro" / diagnosticar com a clínica
1. Consulte os **erros técnicos** do período (e da área, se a pessoa disse onde).
2. Explique em linguagem simples com o **texto para a clínica** e diga **quem resolve**. Se é a clínica
   (ex.: ligar algo em Configurações do Sistema, conceder um acesso), leve a pessoa até lá; se é o
   suporte, oriente a reportar (skill `reportar-e-sugerir`).
3. Se o erro é de um **agente**, a prontidão e as execuções dele estão na skill `designer-agentes`.

### "Quem atende aqui?" / conhecer o corpo clínico
1. **Busca de profissionais** (ativos, opcionalmente por nome). Peça expansão de **especialidades**
   para saber quem faz o quê.
2. Para um específico, use o **detalhe** e expanda o que precisar — se a pergunta é "o registro
   está vigente?", traga os **registros de conselho** (têm UF e validade).
3. "Em quais unidades ele atende?" → expanda **estabelecimentos**. "Quando ele atende?" → a
   **grade-modelo de horários** dá o template (para vaga real, é `secretaria`).

### Convênios: consultar e cadastrar
1. **Listar** os convênios; filtre por **ativos** para os aceitos hoje.
2. Para **adicionar / ativar / desativar** um convênio institucional → **gestão de convênio**
   (pré-visualiza, confirma, aplica).
3. "Quanto o convênio paga / preço por convênio" é `precificador`; "carteirinha do paciente" é
   `secretaria`; "faturar TISS" é `faturamento-convenio`. Aqui é a **entidade** convênio.

### Profissional novo: primeiro, ele vai entrar no sistema?
Pergunte **sempre** antes de criar: "essa pessoa vai usar o sistema (entrar na Central)?"

**Sim, vai entrar → nasce na tela de usuários.**
1. **O assistente não cria esse profissional.** Quem cria é um administrador, na Central, em
   **Configuração › Usuários › Novo Usuário › Criar médico** — ali nascem juntos o login e o registro do
   profissional. Leve a pessoa até lá e diga o que vai precisar (nome, e-mail, conselho).

**Não, só atende / só aparece → o assistente cria.**
1. Confirme com o usuário que a pessoa **não** vai entrar no sistema (ex.: anestesista terceirizado, médico
   de fora que só pede exames, técnico que só aparece na agenda).
2. Peça o **nome** (obrigatório) e, se o usuário quiser, apelido, pronome, CPF e o procedimento ou pacote
   padrão. **Não** peça e-mail nem usuário de login: esta criação não aceita login.
3. Mostre a **prévia**, confirme e grave. O profissional nasce **sem acesso ao sistema**.
4. A ferramenta **recusa**, sem gravar nada: criar sem nome; criar com o identificador de um profissional
   que já existe (para mudar um existente, use a edição); e qualquer tentativa de criar com login — quem
   entra no sistema nasce na Central. Se o serviço recusar os dados (ex.: nome inválido), conte o motivo ao
   usuário, corrija e tente de novo.
5. Se mais tarde essa pessoa **precisar entrar** no sistema, dar o acesso é na Central, por um administrador
   — não por aqui.

**Nos dois casos, depois de criado**, complete **por aqui**: **especialidades** (marque a principal),
**registros de conselho** (CRM/CRO com UF/validade), **vínculo** com a(s) unidade(s), a **grade-modelo de
horários** e **documentos**. CPF é write-only.

### Desativar ou excluir um profissional
1. **Prefira desativar** quando a pessoa saiu de férias ou deixou de atender por um tempo. Desativar
   desliga o login de quem tem (profissional sem login só muda o cadastro).
2. **Excluir** é irreversível: o profissional **some das listas** e não pode mais ser editado, mas o
   **histórico** (vendas, orçamentos, agenda, termos) continua mostrando o nome dele. Também desliga o login
   (se ele tiver) e apaga o vínculo com a conta. Avise antes de confirmar.
3. Profissional que ainda tem **tipos de serviço vinculados** não pode ser excluído: a plataforma recusa com o
   motivo e **nada muda**. Desative em vez de excluir.

### Vestir a marca da clínica (white-label)
1. Reúna o kit (inclua e-mail de contato, site, redes, CNPJ e razão social — eles aparecem nas mensagens e
   documentos): nome, cores (primária/secundária/fundo/texto), tema (claro/escuro), fonte, logos,
   favicon, slogan, contato e, se houver, textos legais.
2. Use a **gestão do estabelecimento** em modo pré-visualização — confira o que seria gravado.
3. Confirme e aplique. Ao revestir um estabelecimento existente, envie **só** o que muda (aplicação
   parcial).

### Onboarding de uma clínica nova (nível conceitual)
1. **Criar** o registro do estabelecimento (o nome é o mínimo).
2. **Vesti-lo** com a identidade (branding) — pré-visualizar, confirmar, aplicar.
3. O resto (profissionais, convênios como contexto de preço, agenda, agentes) é configurado pelas
   áreas próprias — este papel entrega o alicerce.

## Regras e invariantes
- **Parâmetro do site é público.** Nada de segredo ali — o serviço recusa chaves com cara de segredo.
- **Estabelecimento é identidade, não operação.** Aqui não se marca consulta, não se cobra, não se
  atende — só se define quem a clínica é.
- **CPF é write-only.** Pode ser informado ao cadastrar/editar um profissional, mas a **leitura nunca
  o devolve** — as consultas são de propósito institucional e a PII sensível não volta na projeção.
- **Cadastrar ≠ dar acesso.** Editar o profissional é cadastro de **dado**; criar login/senha/
  papel de acesso é **IAM** e fica **fora** (nunca a gestão de acessos). O profissional **com acesso** nasce
  na tela de usuários da Central (login e registro juntos); o assistente não cria esse, só completa e edita.
- **O assistente só cria profissional sem acesso ao sistema.** Pergunte antes se a pessoa vai entrar na
  Central; se vai, o caminho é a Central. Dar acesso depois a quem nasceu sem login também é na Central.
- **Excluir desliga o login e mantém o histórico.** Excluir um profissional corta o acesso dele (se tinha) e
  apaga o vínculo com a conta; ele some das listas, mas o histórico segue com o nome. Confirme com a pessoa e
  prefira desativar.
- **Registro de conselho é público.** CRM/CRO/etc podem ser mostrados (com UF/validade); servem
  para conferir vigência.
- **Grade-modelo ≠ agenda.** O horário do profissional aqui é um **template** de disponibilidade,
  não a ocupação real — não o confunda com slots livres.
- **Especialidade tem uma principal.** Ao ler, distinga a principal das demais.
- **Escrita de identidade pré-visualiza.** Criar/revestir estabelecimento mostra o payload antes de
  gravar; só aplique após confirmar. Ao atualizar, é **parcial** — campos não enviados permanecem.
- **Convênio aqui é a entidade institucional (cadastro), não o preço nem a carteirinha.** Criar/ativar/
  desativar o convênio da clínica é escopo; "quanto paga" é `precificador`, "carteirinha do paciente" é
  `secretaria`, "TISS" é `faturamento-convenio`.
- **Autorização é do MCP.** A skill ensina a intenção; o acesso efetivo depende da permissão do
  usuário — configurar identidade e apenas consultar são níveis diferentes.

## Limites / o que esta skill NÃO cobre
- **Preço, catálogo, tabelas, orçamento** — inclusive cadastrar convênio como contexto comercial →
  `precificador`. Aqui só se **lê** a lista de convênios.
- **Agenda, disponibilidade, pacientes, marcar/remarcar** → `secretaria`. A grade-modelo de
  horários daqui é template, não a agenda real.
- **Conteúdo clínico** (prontuário, receitas, atestados) → `auxiliar-medico`.
- **Comportamento de agentes/bots** (prompts, gatilhos, o que o agente faz) → `designer-agentes`.
  Aqui ficam só os **interruptores** da IA (Configurações do Sistema) e o diagnóstico de erros técnicos.
- **Login / acesso (IAM)** — criar usuário, senha, papel de acesso, reset de senha — é administração de
  identidade privilegiada e fica **fora** (nunca a gestão de acessos). Este papel cadastra o profissional como
  **dado** (registro, especialidades, horários, documentos) e pode **criar** o que não usa o sistema, mas
  **não** cria nem gere o **acesso** de ninguém ao sistema.
- **Agendar por sala** (alocar um recurso num agendamento e bloquear dupla-ocupação) ainda **não** existe —
  o **cadastro** de salas/equipamentos é aqui, mas a **agenda por recurso** é capacidade futura (domínio da agenda).
- **Excluir um estabelecimento** é irreversível e fica fora deste papel.
- Não expõe como estabelecimento, profissionais e convênios são armazenados por dentro — só como
  **configurá-los, consultá-los e pensá-los**.
