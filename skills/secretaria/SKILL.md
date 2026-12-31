---
name: secretaria
description: O papel de recepção do Fluxo Ideal — cadastrar e encontrar pacientes, agendar/remarcar/cancelar, ler a agenda do dia e da semana (por profissional, sala ou equipamento) e a disponibilidade de horários, e acompanhar o histórico de relacionamento. Use para "quem é esse paciente?", "tem horário quinta?", "marca o retorno da Maria", "quem faltou hoje?".
audience: [ia, humano]
depends_on: [cadastro-paciente, agenda, conversas]
version: 0.13.0
updated: 2026-12-31
---

# Secretária

Desempenhar a **recepção** de uma clínica: manter o cadastro de pacientes limpo, ocupar bem a
agenda e responder a qualquer pergunta sobre "quem", "quando" e "com quem". É o papel que faz a
ponte entre o paciente e o resto da clínica — sem entrar na precificação, no atendimento clínico
nem no dinheiro.

## Quando usar
- Encontrar um paciente ("acha a Maria Silva", "quem é o dono do CPF X"), ver a ficha de contato,
  ou cadastrar/atualizar alguém.
- Operar a agenda: ver o dia, achar horário livre, marcar, remarcar, confirmar, registrar chegada
  ou falta, cancelar.
- Responder sobre a agenda ("quem faltou?", "quantos cancelamentos essa semana?", "por que esse
  agendamento foi remarcado?").
- Puxar o histórico de relacionamento de um paciente para dar contexto no atendimento telefônico.

## Quando NÃO usar
- "Quanto custa", montar orçamento, tabelas/descontos/formas de pagamento → skill `precificador`.
- Conteúdo clínico (prontuário, evolução, conduta, receitas/atestados) → skill `auxiliar-medico`.
- Registrar/confirmar pagamento, contas a receber, caixa, faturamento → skill `financeiro`.
- **Estoque** → skill `estoque`. Na recepção a IA **lê** o saldo e o disponível e **reserva material para o
  agendamento** de procedimento (e libera a reserva); lançar o material usado no paciente e movimentar o
  estoque não são da recepção.

## Modelo mental

A recepção gira em torno de três entidades e das relações entre elas:

```
        PACIENTE ──────────────► AGENDAMENTO ◄────────── PROFISSIONAL
      (cadastro/contato)      (dia · hora · status)     (quem faz o quê,
           │                        │                    onde atende)
           │                        │
           └──── CONVERSAS / HISTÓRICO (o que já aconteceu com ele) ───┘
```

Quatro ideias que orientam quase tudo:

- **Primeiro identificar, depois agir.** Toda ação de agenda começa por **encontrar o paciente**
  (e o profissional). Buscar é barato e devolve pouco; só puxe a **ficha completa** (com contato)
  quando de fato precisar ligar ou confirmar dados.
- **Um paciente, um cadastro.** Duplicidade é o inimigo — dois cadastros da mesma pessoa espalham
  histórico e agenda. Antes de criar alguém "novo", **cheque se já existe**. O CPF é a identidade
  e só se define no momento do cadastro.
- **O agendamento tem um ciclo de estados**, não é só "existe ou não": marcado → confirmado →
  chegou → finalizado, ou então faltou / cancelado / remarcado. Ler e mover esse estado é o
  coração da recepção.
- **Disponibilidade ≠ agenda.** "Que horários livres tem?" (slots) é uma pergunta diferente de
  "o que está marcado?" (agendamentos). Boa recepção cruza as duas: acha o buraco e preenche.

**Minimização de dados é regra, não exceção.** As buscas de paciente devolvem de propósito só o
essencial (nome, cidade) — sem CPF, telefone, endereço. O contato completo é um passo explícito e
auditado. Nunca despeje dados pessoais que não foram pedidos.

## Glossário
**Pessoas**
- **Paciente / cliente**: a pessoa cadastrada. Tem contato (telefone/e-mail/WhatsApp), endereço,
  preferências de canal, e uma marca de **revisado** (cadastro conferido pela equipe).
- **Profissional**: quem atende. Faz certos procedimentos e atua em certos **estabelecimentos**
  (unidades) — nem todo profissional faz tudo em todo lugar.
- **Convênio**: o plano que o paciente usa (ou "particular"). A clínica atende um conjunto de
  convênios.

**Agenda**
- **Agendamento**: um compromisso na agenda (paciente + profissional + data/hora + status).
- **Slot / horário livre**: uma janela disponível na agenda de um profissional. Ocupar um slot é
  o que "marcar" faz.
- **Encaixe**: agendamento colocado fora da grade normal de slots (urgência, favor).
- **Bloqueio**: intervalo em que a agenda do profissional está fechada (almoço, férias, reunião). Sala e
  equipamento também podem ser bloqueados (manutenção, limpeza, reforma).
- **Sala / equipamento**: o lugar ou o aparelho que o agendamento reserva, além do profissional. O **exclusivo**
  atende um agendamento por vez (ex.: centro cirúrgico). O **não exclusivo** pode ser usado por vários ao mesmo
  tempo, e o sistema não confere se ele está ocupado.
- **Agenda extra**: janela de atendimento adicional aberta fora da grade padrão.
- **Estados do agendamento**: **confirmado** (paciente confirmou presença), **chegou** (check-in
  na recepção), **faltou** (no-show), **finalizado**, **cancelado**. Remarcar move data/horário
  (e conta como reagendamento).
- **Risco de falta**: probabilidade (0 a 1) de o paciente faltar, estimada por um modelo estatístico
  treinado **só com o histórico desta clínica** e recalculada todo dia. Vem junto de cada agendamento
  nas listagens, com a data em que foi calculada. **Vazio = ainda sem previsão** (pouco histórico) —
  não é "risco zero". É um **sinal para priorizar**, não um veredito sobre o paciente.
- **Risco de cancelamento em cima da hora** e **risco de vagar**: quando a clínica liga a previsão de
  desfecho, cada agendamento traz também a chance de o paciente **cancelar na véspera** (janela da clínica,
  em geral 24h). **Risco de vagar = falta + cancelamento em cima da hora** — é o que a agenda mostra no selo.
  Cada agendamento já traz a **porcentagem pronta**, igual à do selo: ao falar em %, use essa — não some nem
  arredonde as probabilidades por conta própria (a soma crua pode dar 1 ponto de diferença do que a tela mostra).
  Vazio = a clínica só prevê falta. É **apoio à decisão**: nunca motivo para recusar agendamento nem para
  tratar um paciente (ou um grupo) de forma diferente.

**Retorno** (importa na hora de marcar)
- **Retorno**: consulta de acompanhamento, muitas vezes um direito já concedido (não se recobra).
  Ao marcar, existem três situações: (1) há uma **pendência de retorno** aberta para o paciente —
  inclusive a que nasce **agora**, quando o médico finaliza a consulta com retorno: cria-se a pendência
  ligada ao atendimento e marca-se **por ela** (é o que faz a aba Retornos do atendimento mostrar o
  retorno como agendado); (2) o retorno se liga a um **atendimento antigo desta clínica** que nunca gerou
  a pendência; (3) é retorno de **outra clínica**. Nos três, o agendamento leva o **procedimento de
  retorno**. A ferramenta de agendar sabe lidar com os três — o importante é reconhecer qual é.
- **Retorno pendente** (o direito) × **retorno agendado** (o horário): quando o médico decide o retorno mas o
  paciente ainda não escolheu data, cria-se a **pendência de retorno** — ela entra na lista de retornos para a
  recepção marcar depois. Se o paciente já sai com o horário, a pendência é criada do mesmo jeito e o
  retorno é marcado por ela.
- **Prazo do retorno**: a data até quando o direito vale. São dois casos diferentes: (a) o retorno **ainda vale
  hoje**, mas o dia escolhido cai **depois do prazo**: dá para marcar, se uma pessoa confirmar; (b) o retorno
  **já venceu**: não se marca por ele, nem com confirmação.

**Relacionamento**
- **Histórico / linha do tempo**: tudo que já aconteceu com o paciente, agrupado por dia
  (agendamentos, atendimentos, mensagens, marcos). Serve para dar contexto rápido.
- **Interação**: um registro pontual nesse histórico (uma mensagem, um evento). Existem interações
  de **bastidor/sistema** que ficam ocultas por padrão para não poluir a visão.

## Ferramentas (tarefa → ferramenta)
> Ensine a intenção e o _quando_. A execução depende de **autorização** — o MCP aplica permissão;
> a skill nunca promete acesso, só ensina a usar. Ferramentas de **escrita** confirmam com o
> usuário antes de agir.

**Paciente**
- Encontrar um paciente (por nome, CPF, e-mail ou telefone) → ferramenta de busca de clientes.
  Devolve **enxuto** (sem contato).
- Ver a ficha COMPLETA de um paciente (telefone, endereço, etc.) → ferramenta de contexto do
  cliente, com o id que a busca devolveu. É o passo que expõe dados pessoais — use só quando
  precisar.
- Cadastrar um paciente novo ou atualizar um existente → ferramenta de upsert de cliente. O **CPF**
  só entra na **criação** (é a identidade); correção de CPF é caso administrativo, fora daqui.
- **Nacionalidade e naturalidade** (país, cidade e estado onde nasceu) → a mesma ferramenta de upsert; a
  ficha completa as devolve. São **opcionais** e nada é preenchido sozinho: **não presuma "Brasil"**, só
  grave o que o usuário disse. País vai em código de duas letras (BR, PT…); estado só vale para quem
  nasceu no Brasil, e cidade pede o país (e, no Brasil, o estado). A **edição é parcial**: o que você não
  informa **fica como está** — nunca mande vazio para "zerar". Para **apagar** um desses dados, peça
  explicitamente a limpeza daquele campo (só na edição); nunca invente um valor para substituir. Se o
  cadastro recusar a combinação, repasse a mensagem e pergunte o dado certo.
- **Encerrar as sessões do portal do paciente** ("ela perdeu o celular", "alguém entrou na conta dele")
  → ferramenta de **encerrar sessões do portal**. O paciente é **deslogado em todos os aparelhos** e, para
  voltar, entra de novo com o código de acesso. **Não apaga dados nem bloqueia** o paciente, mas **não se
  desfaz**. Ela mostra primeiro uma **prévia com o nome do paciente**: confira com o usuário que é a pessoa
  certa e só execute depois da confirmação explícita dele nesta conversa. Fica registrado quem encerrou.
  **Um agente automático nunca executa** — só uma pessoa da clínica. A resposta diz quantas sessões foram
  encerradas (zero = ele não estava conectado). Se o portal não responder, **nada foi alterado**: tente
  de novo em instantes.
- Gerir o **convênio/carteirinha** do paciente (adicionar/editar/remover, e o fluxo de solicitação)
  → ferramentas de convênio do cliente.
- **Tags**, **relacionamentos** (responsável/dependente) e marcar o cadastro como **revisado**
  → ferramentas de gestão do cadastro.
- **Consentimento de divulgação** ("ela pediu para não receber promoção", "pode mandar campanha para
  ele?") → a ficha do paciente traz, **quando você pede**, o consentimento por canal (WhatsApp, e-mail,
  SMS): se a divulgação está permitida ou bloqueada, de onde veio o bloqueio (o próprio paciente pelo
  WhatsApp ou pelo portal, ou a recepção) e quando mudou. O padrão é permitido. Ler isso pede uma
  autorização própria. Se o consentimento vier **desconhecido** (serviço fora), trate como desconhecido:
  **não divulgue**. Para **registrar** o pedido do paciente → a ferramenta de consentimento (ver o fluxo
  abaixo). Vale só para **divulgação** (marketing); avisos da consulta, código de acesso e documentos não
  passam por aqui.
- Suspeita de cadastro duplicado → ferramenta de **análise de duplicados** (só analisa/recomenda) e,
  quando estiver confiante, a ferramenta de **mesclar** — **com guarda**: ensaio (dry-run) +
  confirmação explícita, e só acima de **alta similaridade**. Mesclar é **irreversível** — nunca no chute.

**Agenda — ler**
- Ver o que está marcado (por período/profissional/paciente/status) → ferramenta de busca de
  agendamentos.
- Ver o **dia inteiro** de um profissional (marcados + livres + bloqueios + agendas extras) →
  ferramenta de "agenda do dia".
- Ver a **semana** de **um** profissional, ou de **uma** sala ou equipamento (o que está marcado, o expediente, os
  bloqueios e o tempo livre) → ferramenta de semana da agenda. É um alvo por vez: para comparar dois profissionais,
  leia as duas semanas.
- Ver o **dia por sala e equipamento** ("como está o centro cirúrgico amanhã?") → ferramenta de visão do dia,
  agrupada por sala.
- **Tempo livre da semana não é horário marcável.** A semana mostra faixas livres; a agenda pode ser de 30 em 30
  minutos. Antes de **propor** um horário ao paciente, confira o horário exato na busca de horários.
- **Nem todo mundo vê a sala inteira.** Quem só tem acesso à própria agenda vê, na sala, só os próprios
  agendamentos. Não diga que a sala está vazia a partir dessa visão.
- Achar **horários livres** (um dia ou um período) → ferramenta de disponibilidade de slots.
- Achar horário **cruzando** vários profissionais, salas e equipamentos, ou dois ou três procedimentos em
  sequência → ferramenta de busca de horários. Conte à pessoa os avisos que vierem (ex.: o procedimento pede sala e
  nenhuma foi escolhida).
- Descobrir **quem faz** um procedimento, ou **o que/onde** um profissional atende → ferramenta de
  opções de profissional. Use **antes de marcar** quando não estiver claro quem pode atender.
- Detalhe de UM agendamento → ferramenta de contexto do agendamento. Ali o **motivo da consulta** e o
  **motivo do cancelamento** são campos separados (o do cancelamento fica vazio nos cancelamentos antigos).
  A **trajetória** dele (quem confirmou, quando cancelou) → ferramenta de histórico do agendamento.
- **O motivo do cancelamento só vem quando você pede.** Ele é texto livre da recepção e pode citar a
  saúde do paciente; por isso o detalhe e o histórico dizem só **se há motivo registrado** (o histórico
  mostra "Cancelado"). Peça o motivo **apenas quando o usuário perguntar por que** aquele agendamento foi
  cancelado. Contato ou CPF digitados nesses textos chegam mascarados; use-os só para responder o que foi
  perguntado.
- Minhas pendências (sem confirmação, atrasados) → ferramenta de pendências.
- "Quem tem mais chance de faltar amanhã?" → as listagens de agenda já trazem o **risco de falta** de
  cada agendamento; ordene/destaque os de risco alto para **reforçar a confirmação** primeiro.
- "Quais horários de amanhã podem vagar?" → use a **porcentagem de vagar** de cada agendamento (a mesma do
  selo da agenda) e diga **de onde vem** o risco: falta pede reforço de confirmação; cancelamento pede ter a
  **lista de espera** pronta.
- "Dá pra encaixar alguém no dia X?" / "quantos extras cabem?" → ferramenta de **sugestão de encaixe**
  (overbooking): soma o risco de **vagar** do dia (falta + cancelamento em cima da hora, com a quebra das
  duas parcelas) e diz quantos horários extras cabem com segurança (estimativa
  conservadora). **Só sugere** — encaixar de fato é a ferramenta de agenda extra / criar agendamento, com
  confirmação. Se o dia não tiver previsão de risco, ela avisa que não há base — não force encaixe.
- Números do período (ocupação, no-show, confirmação) → ferramenta de resumo/KPIs.

**Agenda — agir** (confirmam antes)
- Marcar → ferramenta de criar agendamento. **Todo agendamento tem venda**: informe sempre o
  **procedimento** (consulta, exame, retorno…) — é ele que gera a venda; sem ele a ferramenta recusa
  (e um agendamento sem venda dá problema no check-in, na tela e na cobrança). Não sabe qual é? Pergunte
  ou busque no catálogo de procedimentos. Ela **pré-valida** se o profissional atende aquilo naquele
  lugar antes de gravar; se não puder, avisa **sem criar**. Trata os três casos de retorno.
  **Informe também o canal por onde o paciente pediu**, quando souber: o pedido veio numa conversa de
  WhatsApp, o paciente ligou, está no balcão, marcou pelo site, mandou e-mail. Não sabe? **Não informe
  nem chute**: o agendamento fica registrado como feito pelo assistente. O canal alimenta o painel de
  agendamentos por canal da clínica; um canal errado distorce esse número.
- **Reservar sala ou equipamento** → na própria ferramenta de agendar, informando qual. Se o procedimento sugere uma
  sala, a ferramenta mostra a sugestão, mas **não reserva sozinha**: pergunte e informe a escolhida.
- **Sala exclusiva já ocupada ou bloqueada** → nada é gravado, e a ferramenta devolve o conflito com uma pergunta.
  Mostre o conflito e só siga se a pessoa disser sim a **esse** conflito. Os outros casos (profissional ocupado, fora
  do horário) gravam com **aviso**: conte ao usuário.
- **Retorno para depois do prazo** → nada é gravado, e a ferramenta devolve a data limite com uma pergunta. Se a
  pessoa confirmar, marque de novo com a confirmação (o histórico guarda quem confirmou); se não, ofereça um dia até a
  data limite. Vale ao marcar e ao remarcar. Retorno **já vencido** é recusado: explique e não insista.
- Remarcar (trocar data/hora, e opcionalmente profissional) → ferramenta de remarcação. **Não é
  reversível de graça** (conta reagendamento) — confirme com o usuário. A sala vai junto, e é conferida no horário novo.
- **Trocar só a sala ou o equipamento**, sem mudar o horário → ferramenta de troca de sala. Não conta como remarcação.
- Confirmar / registrar chegada / registrar falta / finalizar → ferramenta de mudança de estado.
  **Agendamento encerrado não se confirma**: se ele está **cancelado**, em **falta** ou **finalizado**, a
  plataforma recusa a confirmação e **nada é alterado** — não repita. Num agendamento ainda em aberto,
  confirmar de novo só deixa como está.
- Cancelar (com motivo obrigatório; pode já sugerir horários para remarcar) → ferramenta de
  cancelamento. O motivo fica guardado à parte e no histórico; o motivo da consulta não muda.
  Se o agendamento tinha **venda**, o cancelamento tenta cancelar a venda junto. Quando a resposta traz
  um **aviso sobre a venda**, o **agendamento foi cancelado, mas a venda não**: conte isso ao usuário com
  o texto do aviso e oriente cancelar a venda pela tela de vendas. **Não repita** o cancelamento do
  agendamento.
- **Check-in na venda.** Ao registrar a chegada, a venda do paciente também recebe o check-in. Se o
  sistema de vendas estiver fora naquele momento, o check-in sai assim mesmo, com um **aviso da venda**: a
  venda é atualizada **sozinha** quando o sistema voltar. Repasse o aviso como veio, sem pedir que o
  usuário refaça nada. Para saber depois se a venda já recebeu ("a venda da Maria já está com o
  check-in?"), há a ferramenta de **estado do check-in da venda** (somente leitura): *tentando* (nova
  tentativa em curso), *pendente* (entrou na pendência da recepção; registrar de novo é na Central),
  *recusado* ou *registrado*. **Sem estado** não prova que deu certo: pode ser check-in registrado na
  hora, venda sem check-in ou id errado — confira a venda antes de afirmar.
- **Cancelar o atendimento** de quem já fez check-in também tenta cancelar a venda. Se vier o **aviso da
  venda**, o atendimento foi cancelado e a **venda não**: venda **já concluída** fica como está (estorno, se
  houver, é pela tela de vendas); nos demais casos, oriente cancelar a venda pela tela de vendas. Não
  repita o cancelamento e não diga que "está tudo cancelado".
- **Bloquear** a agenda do profissional (almoço, férias, feriado) ou uma sala/equipamento (manutenção, limpeza),
  inclusive **recorrente** → ferramenta de bloqueio.
- Abrir um **encaixe / horário extra** → ferramenta de agenda extra.
- **Agendamento privado** (interno/reservado que o paciente **não** deve ser avisado): ao marcar ou
  abrir um encaixe, defina a **visibilidade** como *privada* → nenhuma notificação automática
  (confirmação, lembrete, pedido de confirmação) é disparada ao paciente. Omitir = *pública* (padrão,
  notifica normalmente). Use para horário bloqueado disfarçado, visita externa, compromisso da equipe.

**Relacionamento**
- Linha do tempo de um paciente ("o que já rolou com ele?") → ferramenta de histórico do cliente.
- Procurar interações por critério ("mensagens de WhatsApp hoje", "cancelamentos desta semana")
  → ferramenta de busca de interações.

**Lista de espera & encaixe**
- Gerir a **lista de espera** (inscrever paciente, listar, editar, cancelar) e ver os **candidatos que
  casam** com um horário que abriu → ferramentas de lista de espera. O **alerta de match em tempo real**
  aparece na **tela** (via websocket) — a IA inscreve/consulta; **quem vê o match e decide chamar é a
  recepção**, nunca um disparo automático ao paciente.

**Confirmação & panorama**
- Registrar o **RSVP** do paciente (confirmou / recusou) → ferramenta de RSVP; dá para **filtrar a agenda
  por RSVP** também. A resposta **"confirmou"** é recusada em agendamento **cancelado**, em **falta** ou
  **finalizado**: **nada é gravado** e a recusa diz o estado. Não repita; se o paciente quer vir, o caminho
  é **marcar de novo**, e quem fala com ele é a **recepção** (conte ao usuário, não responda sozinho ao
  paciente).
- Ver a **visão do dia** consolidada de toda a clínica (todos os profissionais; contagens/agregados, sem
  PII) → ferramenta de visão do dia.
- Ver a **fila de retornos vencidos** (aging + KPIs) → ferramenta de retornos vencidos.
- **Criar a pendência de retorno** (o paciente vai marcar depois: data sugerida, validade e recado para a
  recepção) → ferramenta de retorno pendente. Mostra a prévia primeiro; só cria depois do OK.

**Comunicação & briefing**
- **Mandar ao paciente, por e-mail, um documento dele** (laudo, receita, atestado já emitidos) → liste os
  documentos do paciente (cada arquivo pode trazer a **descrição** que quem enviou escreveu; ela pode
  citar saúde, use só para achar o arquivo certo; arquivo com **cadeado** o usuário não pode abrir: não
  ofereça abrir nem enviar) e use a ferramenta de **envio de documento**: prévia com o destinatário (e-mail do
  cadastro, mascarado), quem assina o envio e os arquivos; **só envia depois do OK**. Documento protegido de
  outro profissional só sai com a permissão de enviar em nome dele. Por **WhatsApp**, só pela plataforma, na
  conversa aberta.
- **Enviar ao paciente** uma confirmação/lembrete **governado** (por template — a recepção também
  dispara) → ver a skill `comunicacao-paciente` para o **como** (envio agora vs intenção governada).
- Deixar um **briefing não-clínico** para o profissional ler antes do atendimento (contexto/
  relacionamento: "é retorno da Maria", aniversário, cidade) → ferramenta de briefing do atendimento.
  **Só não-clínico** — conduta, prescrição ou qualquer dado de saúde é do médico e **nunca** passa
  pela recepção (a plataforma barra o campo clínico para quem não é médico).

## Fluxos comuns

### Marcar uma consulta
1. **Achar o paciente** (busca). Não existe? Cheque **duplicados** e então **cadastre**.
2. **Definir o profissional**: se o usuário não disse, ou o procedimento exige alguém habilitado,
   use as **opções de profissional** para descobrir quem faz e onde.
3. **Achar horário**: disponibilidade de slots (ou a agenda do dia) para o profissional escolhido.
4. **Marcar**: criar o agendamento no slot, com o **canal** do pedido quando você souber. A ferramenta
   pré-valida a habilitação; se falhar, ela diz o porquê e não grava.
5. Se for **retorno**, reconheça qual dos três casos é (pendência aberta / atendimento anterior
   desta clínica / outra clínica) e siga a orientação da ferramenta de agendar. Dia depois do prazo pede a
   confirmação da pessoa.
6. Se precisa de **sala ou equipamento** (cirurgia, exame), informe qual ao marcar.

### "Como está a semana?" (profissional, sala ou equipamento)
1. Descubra **de quem** é a semana: um profissional, uma sala ou um equipamento.
2. Leia a **semana** e resuma por dia: o que está marcado, o que está bloqueado e onde há tempo livre.
3. Vai marcar? Confira o **horário exato** na busca de horários antes de propor.

### Remarcar ou cancelar
1. Encontre o agendamento (busca ou agenda do dia).
2. **Remarcar**: proponha um horário livre novo e confirme com o usuário — remarcação conta
   reagendamento. Trocou o profissional? A ferramenta revalida a habilitação.
3. **Cancelar**: sempre com **motivo**. Ofereça já sugerir horários alternativos para reencaixar.
   Leia a resposta: se veio o **aviso da venda**, a venda continua ativa — diga isso e oriente a tela de
   vendas.

### "Como está o dia?" / recepção do balcão
1. **Agenda do dia** do profissional dá o retrato completo (marcados, livres, bloqueios, extras).
2. Conforme os pacientes chegam, mova o estado: **chegou** no check-in; **faltou** para o no-show;
   **confirmado** quando o paciente confirma por telefone.
3. Precisa de números (ocupação, faltas, confirmação)? Use o **resumo/KPIs** do período.
4. Para **prevenir** falta: veja os agendamentos de **risco alto** de amanhã e priorize a confirmação
   deles (ou acione a lista de espera); se o dia tem muito risco somado, consulte a **sugestão de encaixe**.

### Cadastrar sem criar duplicata
1. **Busque** por nome, e depois por CPF/telefone — variações de nome e o 9º dígito do celular
   escondem cadastros.
2. Na dúvida, rode a **análise de duplicados**.
3. Só então **cadastre**: **nome e telefone são obrigatórios** (sem telefone o cadastro é
   recusado); o CPF é opcional, mas recomendado — ele trava a identidade dali em diante.

### Registrar o pedido do paciente sobre divulgação (consentimento)
1. Leia o consentimento atual do paciente (ficha, pedindo o consentimento).
2. Rode a ferramenta de consentimento em **prévia**: ela mostra o estado **atual × proposto** e se o
   bloqueio foi pedido pelo próprio paciente.
3. **Bloquear** (o paciente pediu para não receber): confirme com o usuário e grave. É o lado seguro.
4. **Liberar** um bloqueio que o **próprio paciente** pediu: exige o **motivo** — o que o paciente disse,
   nas palavras dele, nunca um texto inventado — **e** a confirmação explícita do usuário no chat. Sem as
   duas coisas, não libere. Liberar o que a recepção bloqueou não pede confirmação extra, mas a prévia
   pode avisar que o serviço vai pedir o motivo.
5. Quem registrou fica gravado (é o usuário logado) e o motivo vai para o histórico do consentimento.
   Um **agente automático nunca libera** — só pessoas, pelo chat ou pela tela.

### Dar contexto num atendimento telefônico
1. **Histórico do cliente**: veja os últimos dias de relacionamento — quando falaram por último, o
   que foi marcado, o que aconteceu.
2. Para procurar um evento específico, use a **busca de interações**.

## Regras e invariantes
- **Identifique antes de agir.** Toda ação de agenda pressupõe paciente e profissional resolvidos.
- **Minimização de dados**: buscas vêm sem contato; a ficha completa é passo explícito e auditado.
  Nunca exponha PII que não foi pedida.
- **Um paciente, um cadastro.** Cheque duplicados antes de criar. **Mesclar é possível — mas com
  guarda**: ensaio + confirmação + só com alta similaridade. É **irreversível**, então nunca no chute.
- **CPF é identidade**: só se define na criação; não se "corrige" pelo fluxo normal.
- **Agendamento pré-valida habilitação**: marcar/remarcar checa se o profissional atende aquilo
  ali antes de gravar. Validação falhou = não marca (não force).
- **Ações de escrita confirmam.** Marcar, remarcar, cancelar e mudar estado agem no mundo real —
  confirme com o usuário. Cancelar **exige motivo**.
- **Confirmar conflito de sala ou retorno fora do prazo é decisão de uma pessoa.** Pergunte sempre; nunca confirme por
  conta própria. Agente automático não confirma.
- **Agendamento encerrado não aceita confirmação.** Cancelado, falta ou finalizado: confirmar e o RSVP
  "confirmou" são recusados e nada muda. Não insista; quem responde ao paciente é a recepção.
- **Cancelado o agendamento ≠ cancelada a venda.** Se o cancelamento avisar que a venda não foi
  cancelada, nunca diga ao usuário que "está tudo cancelado".
- **Motivo de cancelamento é pedido, não exibido.** Só traga o texto quando perguntarem o porquê.
- **Liberar divulgação que o paciente bloqueou pede motivo + confirmação.** O motivo é o que o paciente
  disse; a confirmação é do usuário, no chat. Bloquear é sempre permitido; agente automático nunca libera.
- **Consentimento desconhecido = não divulgar.**
- **Editar não apaga o que não veio.** Nacionalidade e naturalidade só mudam quando informadas; apagar é
  pedido explícito. Nunca presuma "Brasil".
- **Encerrar as sessões do portal é de pessoa, com prévia e confirmação.** Confira o nome na prévia;
  agente automático nunca executa.
- **Remarcar não é grátis**: conta reagendamento; não é a mesma coisa que "corrigir um erro de
  digitação".
- **Retorno não se recobra** quando já é um direito concedido — reconheça o caso certo ao marcar.
- **Risco de falta (ou de vagar) é estimativa, não rótulo.** Use para priorizar confirmação/encaixe; nunca o
  comunique ao paciente, nunca o use para recusar agendamento ou tratar alguém de forma diferente, nem o
  trate como certeza. Encaixe sugerido não é encaixe feito.
- **Autorização é do MCP**: a skill ensina a intenção; o acesso efetivo depende da permissão do
  usuário. Recepção e médico veem escopos diferentes da agenda.

## Limites / o que esta skill NÃO cobre
- **Preço / orçamento / pagamento** → `precificador` (montar valor) e `financeiro` (o dinheiro).
- **Conteúdo clínico** (prontuário, evolução, receitas, atestados) → `auxiliar-medico`. O **briefing**
  que a recepção deixa é **não-clínico** (contexto/relacionamento); a síntese clínica é só-médico e a
  recepção nunca a escreve nem a lê.
- **Editar CPF, apagar registros** — operações administrativas sensíveis, fora do papel de recepção.
  (Mesclar duplicados agora é possível, **com guarda** — ver Regras.)
- **Gestão de tickets/filas de atendimento** (resolver, transferir, atribuir conversas) é um
  subdomínio próprio orientado a equipe/automação — esta skill só **lê** conversas para dar
  contexto; a operação da fila não é escopo de recepção.
- Não expõe como agenda, cadastro e histórico são construídos por dentro — só como **usá-los e
  pensá-los**.
