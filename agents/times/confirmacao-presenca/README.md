# Time: confirmacao-presenca

**Confirma a presença do paciente por WhatsApp — e cuida da resposta sozinho.**

Quando um agendamento se aproxima, este time arma a confirmação, e quando o paciente responde (pelo
botão do WhatsApp), triage: confirmou → confere que o agendamento é desse paciente, confirma e
fecha o atendimento (se o agendamento não está mais ativo, não confirma e passa para a recepção
responder e oferecer remarcar); pediu ajuda → encaminha à recepção; respondeu algo fora do padrão → escala para a
IA interpretar.

**Atendimento privado** (o assunto é sigiloso, com um profissional): o time só
confirma pelo botão e deixa uma nota. Não manda para a fila, não troca o responsável e não encerra
o atendimento — o resto fica com o profissional.

## Agentes
- **armar_confirmacao** (script): prepara a confirmação e inscreve o bot como observador da conversa.
- **triagem_confirmacao** (script): lê a resposta do paciente e decide o desfecho (confirmar /
  escalar / encaminhar).
- **confirmador_presenca** (IA): entra quando a resposta é livre (não-estruturada) e precisa de
  interpretação.

## Config editável por clínica (knobs)
- **`fila_humana`** (padrão `atendente`): o **nome do papel** (role) da recepção. A conversa que precisa de
  uma pessoa vai para a fila do primeiro time de atendimento ativo que tem esse papel, e o time é avisado. Sem
  time com esse papel, vai para a fila geral.

## O que este time pede (permissões)
- `agendamento:confirm` — confirmar o agendamento quando o paciente confirma.
- `agendamento:read` — conferir, antes de confirmar, que o agendamento é do paciente da conversa.
- `conversa:operar`, `conversa:observar_terceiros` — ler/comentar a conversa e observar respostas.
- `ticket:assign`, `ticket:resolve`, `ticket:transfer` — assumir, fechar e mandar o atendimento para a fila
  (os nomes das permissões ficaram os de antes do assunto).
- `mensageria:enviar_intencao` — disparar a mensagem de confirmação.

## Risco: **médio**
- 👁️ **Toca dados de atendimento/conversa do paciente** (operar conversa, confirmar agendamento).
- ✅ **Não** envia dados para fora do sistema (só usa os canais internos/oficiais). **Não** age em
  modo automático silencioso — segue o roteiro de confirmação.

## Capabilities usadas
`agendamento.confirmar_agendamento`, `agendamento.buscar_agendamento`, `interacoes.ler_conversa`, `interacoes.resolver_conversa`,
`interacoes.comentar`, `interacoes.inscrever_observador`, `interacoes.desinscrever_observador`,
`interacoes.obter_atendimento`, `interacoes.assumir_atendimento`, `interacoes.fechar_atendimento`,
`interacoes.atendimento_para_fila`.

## Versões
| Versão | O que mudou |
|---|---|
| **1.8** | O atendimento da conversa passa a ser o **assunto** (o ticket saiu, fluxo-ideal#3744). O time lê, assume, fecha e manda para a fila o atendimento pelas rotas novas do interações. A fila da recepção vai para o time de atendimento que tem o papel `fila_humana` (o time é avisado); sem time, para a fila geral. Precisa do interações com o atendimento por conversa: quem instalou reimporta o time depois de atualizar o interações |
| 1.7 | Só arrumação no roteiro da triagem (comentário e ordem de uma variável). O comportamento é o mesmo da 1.6 |
| 1.6 | Paciente que toca em confirmar num agendamento que não está mais ativo (cancelado, falta ou finalizado): o time não confirma, não agradece e não responde. Deixa uma nota ("responda ao paciente e ofereça remarcar") e passa a conversa à recepção, que responde. Em atendimento privado, só a nota. Antes, a conversa ficava parada sem nota |
| 1.5 | A fila das conversas que precisam de uma pessoa (`fila_humana`) passa a vir como `atendente`, o papel da recepção. Antes vinha `recepcao`, que não é um papel, e essas conversas ficavam em "Não atribuídas". Quem já instalou: confira o valor na Central |
| 1.4 | Atendimento privado: só confirma pelo botão e deixa uma nota; confere que o agendamento é do paciente antes de confirmar |
