# Fluxo Ideal — Agents (times de agentes instaláveis)

Catálogo **público** de **times de agentes** oficiais do Fluxo Ideal, prontos para uma clínica
**instalar** na própria conta (Central → Inteligência Artificial → **Importar**, colando o link do
`manifest.json` de um time).

> **Diferença para `../skills/`:** uma _skill_ é conhecimento conceitual (uma IA **entende** o
> domínio). Um _agente_ é uma **automação instalável** — ele **age**. Por isso o manifesto de um
> agente carrega mais do que uma skill, e tem um charter próprio (abaixo).

## Charter desta pasta (o que tem e o que NÃO tem)

Um manifesto de agente é **configuração declarativa** — "comportamento de agente é dado, nunca
código de serviço". Ele **contém**, por necessidade:

- **Declaração de permissões (RBAC)** que o time precisa — é a **superfície de consentimento**: a
  clínica precisa ver o que está autorizando (como um app que pede "acesso à câmera"). Não é a
  matriz de permissões do sistema; é o **pedido** de um time.
- **Comportamento**: a instrução (prompt) de um agente de IA e/ou o roteiro determinístico de um
  agente-script. Isso é **dado editável**, não o código-fonte da plataforma.
- **Capabilities**: cada ação cita uma **capability nomeada** (ex.: `interacoes.comentar`), nunca a
  rota interna. O endereço real do endpoint é resolvido **em privado** pelo backend da clínica na
  hora de instalar.

E **NÃO contém** (por design):

- ❌ endpoints/rotas internas (as ações citam capability, não `service`+`path`);
- ❌ endereços de rede, IPs, portas, hostnames;
- ❌ segredos, tokens ou chaves internas;
- ❌ dados de paciente / conteúdo sensível.

## Segurança da instalação (por que é seguro instalar)

1. **Sem escalonamento de privilégio.** A instalação roda com **o seu acesso** (o do usuário que
   importa). Um manifesto que "pede" acesso a prontuário só recebe se você já puder conceder. Ninguém
   ganha poder novo importando.
2. **O porteiro checa em toda ação.** Em runtime, o RBAC do service-account do agente é a trava real
   — a declaração no manifesto é um _pedido_, não uma _chave_.
3. **Consentimento informado.** A tela de importar mostra um **cartão de risco** (lê dados de
   paciente? envia algo pra fora? age sozinho?) antes de aplicar.

## Reimportar um time (o que muda e o que fica)

Importar de novo um time já instalado atualiza o **comportamento** dos agentes (roteiro, instrução, ações, gatilhos),
mas **não mexe no liga/desliga** que a clínica escolheu:

- **Agente:** o `enabled` do manifesto só vale quando o agente é criado (primeira importação ou depois de apagado).
- **Gatilho de evento:** casa pelo evento **e** pelo filtro. O gatilho que já existe mantém o liga/desliga da clínica;
  gatilho novo (outro evento ou outro filtro) entra como o manifesto diz. Dois gatilhos idênticos no mesmo agente são
  ambíguos: o liga/desliga deles não é preservado.
- **Gatilho de relógio** (`cron` ou `every_seconds`): se o agente tem **um único** gatilho de relógio antes e depois,
  ele é o mesmo gatilho mesmo que o horário mude. Com mais de um, **mudar o horário conta como gatilho novo** (entra
  como o manifesto diz).

## Duas pastas: produtivos vs. exemplos

- **[`times/`](./times/) — times PRODUTIVOS (para a clínica instalar e usar).** Resolvem problemas
  comuns; são o que uma clínica importa na Central. É aqui que você procura para **reusar**.
- **[`exemplos/`](./exemplos/) — exemplos DIDÁTICOS (para quem desenha agentes).** Mostram *o que dá
  para fazer* e *como*; são ponto de partida para adaptar, **não** produtos para instalar como estão.
  O material conceitual está na skill [`designer-agentes`](../skills/designer-agentes/SKILL.md).

## Times produtivos disponíveis

> O catálogo que a Central mostra na tela de importar vem de [`times/index.json`](./times/index.json) —
> **derivado** dos manifestos. Mudou um time? Rode `python scripts/build-agents-index.py` e commite o
> `index.json` junto.

| Time | O que faz | Agentes | Risco |
|------|-----------|---------|-------|
| [briefing](./times/briefing/) | Cartão de contexto do paciente antes do atendimento | 1 (IA) | médio |
| [confirmacao-presenca](./times/confirmacao-presenca/) | Confirma presença por WhatsApp e triage a resposta | 3 (2 script + 1 IA) | médio |
| [confirmacao-diaria](./times/confirmacao-diaria/) | Varre 1×/dia os agendamentos não confirmados (hoje+amanhã) e convida à confirmação por WhatsApp | 1 (script) | médio |
| [lembrete-rapido](./times/lembrete-rapido/) | A cada 15 min, manda o lembrete por WhatsApp ~2h antes do agendamento (nunca antes das 8h), sem duplicar e com falha visível | 1 (script) | médio |
| [jornada-cuidado](./times/jornada-cuidado/) | Vincula tarefas à jornada e avança/fecha fases | 2 (script) | médio |
| [jornada-avisos](./times/jornada-avisos/) | Avisa a equipe sobre pendências de SLA da jornada | 1 (script) | médio |
| [notas-fiscais](./times/notas-fiscais/) | Emite a NFS-e do serviço feito no nome de quem pagou (prevista → em formação → Revisar/governo) e envia por e-mail, por tabelas de regras da clínica | 4 (script) | alto |
| [aprovacao-desconto-avisos](./times/aprovacao-desconto-avisos/) | Avisa quem aprova o desconto acima do teto, abre a tarefa, aprova/recusa pelo aviso em nome de quem clicou, avisa a equipe da decisão e fecha a tarefa (recusa: manter ou cancelar a venda) | 5 (script) | alto |
| [pedido-carteirinha](./times/pedido-carteirinha/) | Lê a carteirinha (foto ou texto) que o paciente manda em resposta ao pedido pelo WhatsApp e cria a solicitação de convênio para a recepção aprovar; o que não entender vai para a recepção | 3 (2 script + 1 IA) | médio |
| [laudo-aviso](./times/laudo-aviso/) | Quando o resultado de um exame é liberado (pela médica ou automaticamente), avisa o paciente que há um resultado novo no portal, sem citar o exame, uma vez por exame (app do paciente, WhatsApp ou e-mail). Vem desligado | 1 (script) | médio |
| [laudo-liberacao-automatica](./times/laudo-liberacao-automatica/) | Quando o laudo é ligado ao exame, libera o resultado ao paciente **sem a revisão da médica**, só nos tipos de exame marcados com "Liberação automática". Vem desligado; ligar exige o ok do responsável | 1 (script) | alto |
| [estoque-avisos](./times/estoque-avisos/) | Todo dia útil de manhã, avisa os papéis escolhidos pela clínica sobre lote vencido ou perto de vencer, saldo abaixo do mínimo do local, consignado perto do prazo e procedimento concluído sem baixar o kit, num único resumo e sem aviso repetido; abre uma tarefa de reposição por produto e local abaixo do mínimo; e toda semana manda por e-mail a cada fornecedor do consignado o que foi usado e aguarda reposição (identificação mínima do paciente) | 3 (script) | alto |
| [tcle-concluido-aviso](./times/tcle-concluido-aviso/) | Quando o TCLE de uma venda fica completo, mostra um cartão na tela do papel escolhido (padrão: médico) com o botão para abrir o termo na venda (snippet; entra desligado) | 1 (script) | baixo |
| [aniversario-atendimento](./times/aniversario-atendimento/) | Ao abrir o atendimento no dia do aniversário do paciente, mostra a quem abriu um selo "Aniversário hoje" no cabeçalho e um cartão com a mensagem de parabéns pronta (snippet com gatilho de navegação; entra desligado; lê dado sensível do paciente) | 1 (script) | médio |
| [whatsapp-orcamento](./times/whatsapp-orcamento/) | Ao abrir o orçamento, mostra a quem abriu um botão no canto que leva à conversa com o paciente na Central de Conversas (snippet com gatilho de navegação; entra desligado) | 1 (script) | baixo |
| [bloqueio-pedido-remocao-avisos](./times/bloqueio-pedido-remocao-avisos/) | Quando alguém pede para remover um bloqueio da agenda, avisa na tela quem criou o bloqueio, o dono da agenda e o papel escolhido (padrão: administrador); no desfecho, fecha o aviso e conta a quem pediu | 2 (script) | baixo |

Cada pasta tem o `manifest.json` (para importar) e um `README.md` (o que faz, o que pede, o risco).

> **Nota:** estes são os times **oficiais/verificados**. Manifestos de terceiros/não-verificados são
> um tier separado (com assinatura e travas próprias) — ainda não habilitado.

## Exemplos didáticos

| Exemplo | Mostra o padrão de |
|---------|--------------------|
| [avisos-diretivas-ui](./exemplos/avisos-diretivas-ui/) | Diretiva de UI: aviso/ação na tela (toast/modal com botões; link vs. round-trip) |

Veja **[`exemplos/`](./exemplos/)** para o índice e como usá-los — comece pela skill
[`designer-agentes`](../skills/designer-agentes/SKILL.md).
