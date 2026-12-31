# confirmacao-diaria — varredura diária de confirmação de consulta

Time de **1 agente `script`** que, **uma vez por dia**, junta os agendamentos de **hoje + amanhã**
que o paciente **ainda não confirmou** e dispara **uma campanha** convidando à
confirmação (1 mensagem por agendamento), pelo **app do paciente** ou pelo **WhatsApp**. É só a **ida** — a
resposta do paciente pelo WhatsApp (o clique do botão) é tratada pelo time [confirmacao-presenca](../confirmacao-presenca/), que confirma o
agendamento. Os dois se complementam: este **convida**, aquele **recebe**.

## O que faz

| Gatilho | Comportamento |
|---|---|
| `cron` (1×/dia, às 9h de `America/Sao_Paulo`) | lista os agendamentos **não confirmados** de hoje+amanhã → monta 1 destinatário por agendamento (levando o vínculo do agendamento) → dispara a campanha com o template de confirmação |

- **Quem entra:** agendamento **público**, ainda **não confirmado** (nem pela recepção, nem pelo
  paciente) e sem recusa, fora dos status terminais (`Cancelado`/`Falta`/`Finalizado`).
- **Por onde vai:** pelo app, quando o paciente tem o app do portal com os avisos ligados e a clínica deixou ligada
  a opção "Lembretes pelo app primeiro"; senão, ou se o aviso do app falhar, pelo WhatsApp, como antes. Quem escolhe é
  o serviço de mensagens, paciente a paciente. No app, o toque abre a consulta no portal, e é lá que ele confirma.
- **Antecedência mínima (mesmo dia):** para HOJE, só entram consultas que começam a partir de
  `agora + min_lead_minutos` (não faz sentido pedir confirmação de algo perto demais). Para AMANHÃ,
  sem filtro de horas.
- **Uma mensagem por agendamento:** quem tem consulta hoje **e** amanhã recebe as duas, e confirma
  cada uma — o vínculo do agendamento viaja em cada envio para a resposta cair no lugar certo.

## Capabilities que pede (superfície de consentimento)

| Grant | Para quê |
|---|---|
| `agendamento:list` | listar os agendamentos não confirmados da janela |
| `campanha:disparar` | criar/agendar a campanha em lote |

As ações citam as capabilities `agendamento.listar_agendamentos` e `interacoes.agendar_campanha` —
o endereço real é resolvido em privado na instalação. **Risco: médio** (envia mensagem ao paciente;
não lê prontuário; age sozinho no horário configurado).

## Config editável por-clínica (sem redeploy)

- `min_lead_minutos` (`120`): antecedência mínima para o mesmo dia (2h).
- `tz_offset` (`-03:00`): fuso da clínica — usado para decidir "que dia é" e para exibir o horário.
- `status_pular`: status ignorados (`Cancelado`, `Falta`, `Finalizado`).
- `per_page` (`100`): tamanho de página da varredura.
- `canal_policy` (`canal_preferido`): por onde o convite vai. `so_whatsapp` = só WhatsApp, como até a 1.7. Para desligar o
  app em todos os lembretes da clínica, use a opção "Lembretes pelo app primeiro" da mensageria.
- `template_slug` (`confirmar_presenca`): o template de confirmação (o mesmo que arma o time de volta).
- `nome_campanha`: prefixo do nome da campanha do dia.

> **Fuso é levado a sério:** a decisão de dia e o horário exibido saem do **instante absoluto** de
> cada agendamento trazido para o `tz_offset` da clínica — não de fatiar texto — para não errar a
> virada de meia-noite quando o horário vier em UTC.

## Instalação (Central → Inteligência Artificial → Importar)

1. Importe este `manifest.json` (cole o link na tela de importar).
2. Conceda ao service-account os grants `agendamento:list` e `campanha:disparar`.
3. Ajuste, se quiser, a **hora do disparo** (o `cron`) e o `min_lead_minutos`.

> **Atenção ao ligar:**
> - **Hora do disparo:** o gatilho traz o fuso (`0 9 * * *` em `America/Sao_Paulo` = 9h de Brasília).
>   Para mudar a hora, troque o `cron` e mantenha o `tz`: sem `tz`, a expressão é lida em UTC.
> - **Reimporte longe da hora do disparo:** trocar o gatilho bem na hora dele pode fazer o envio do dia sair duas
>   vezes ou não sair. Reimporte fora da janela das 9h e, no dia seguinte, confira que houve um envio só.
> - **Não duplicar:** se a clínica já envia confirmação por consulta (véspera), decida qual fica —
>   este time é a varredura diária em lote (rede de segurança), não some com a outra automaticamente.

## Versões
| Versão | O que mudou |
|---|---|
| **1.8** | O convite vai pelo canal preferido: app do paciente primeiro, quando a clínica deixa e ele tem os avisos ligados; senão, WhatsApp. Agendamento **Finalizado** deixa de receber convite (a lista antiga citava `Atendido` e `Realizado`, que não existem na agenda). Nenhuma permissão nova. Exige o serviço de mensagens com campanha por canal preferido |
| **1.7** | O gatilho passa a dizer o fuso: `0 9 * * *` em `America/Sao_Paulo`. A hora do envio não muda (antes era `0 12 * * *` sem fuso, lido em UTC, que também dá 9h de Brasília). Reimportar mantém o liga/desliga da clínica e traz a hora do manifesto: quem tinha trocado a hora na Central confere depois |
