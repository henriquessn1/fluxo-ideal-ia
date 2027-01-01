# bloqueio-pedido-remocao-avisos — aviso do pedido de remoção de bloqueio

Time de **2 agentes `script`** (sem IA, sem custo de token). Quando alguém pede para remover um **bloqueio da agenda**
que não pode remover, avisa na tela quem pode atender. Quando o pedido é resolvido, fecha o aviso para todos e conta o
desfecho a quem pediu.

## O que faz

| Agente | Gatilho | Comportamento |
|---|---|---|
| `bloqueio_remocao_pedido_aviso` | evento `agendamento.bloqueio_remocao_pedida` | lê o nome de quem pediu → mostra a janela de aviso a quem criou o bloqueio, ao dono da agenda e ao papel escolhido |
| `bloqueio_remocao_desfecho_aviso` | evento `agendamento.bloqueio_remocao_resolvida` | fecha o aviso do pedido para todos → avisa quem pediu, no canto da tela |

```text
┌──────────────────────────────────────────────────┐
│ Pedido de remoção de bloqueio                    │
│ (Nome) pediu para remover um bloqueio da agenda. │
│ • Bloqueio: 15/01/2027, das 08:00 às 12:00       │
│ • O que remover: só este dia                     │
│ Abra o bloqueio para remover ou recusar o pedido.│
│                       [ Fechar ] [ Abrir bloqueio ]│
└──────────────────────────────────────────────────┘
```

- **Persistente:** quem não estava na Central vê ao entrar. "Fechar" fecha só para aquela pessoa. O aviso vence em
  7 dias; o pedido continua na janela do bloqueio.
- **Não decide nada:** remover e recusar são feitos na janela do bloqueio, por quem tem a permissão.
- **Quem pediu não recebe o próprio pedido** como criador ou dono da agenda. Criador e dono iguais recebem uma vez.
- **Quem está em dois grupos pode ver dois avisos** (por exemplo, o administrador que também criou o bloqueio). Os dois
  fecham juntos no desfecho.
- **Sem criador e sem dono** (bloqueio antigo ou só de sala): avisa só o papel.
- **O motivo não aparece no aviso**, nem o do pedido nem o da recusa: ele é lido na janela do bloqueio.
- **O desfecho não cobre a tela** de quem pediu: aparece no canto e fica até a pessoa fechar (vence em 7 dias). Quem
  estava fora vê ao entrar.
- **Evento repetido não repete o aviso**, nem o do pedido nem o do desfecho.
- **Falha visível:** se um aviso não puder ser mostrado, a execução fica com `acao_bloqueada` e a etapa.

O que quem pediu lê no desfecho:

| Desfecho | Texto |
|---|---|
| removido | O bloqueio de 15/01/2027 foi removido. |
| pediu a série, saiu a série | O bloqueio de 15/01/2027 foi removido, com a série toda. |
| pediu a série, saiu só o dia | Foi removido o bloqueio de 15/01/2027. A série continua. |
| recusado | O pedido para remover o bloqueio de 15/01/2027 foi recusado. Se houver motivo, ele aparece na janela do bloqueio. |

## Capabilities que pede (superfície de consentimento)

| Papel (service-account) | Grants | Para quê |
|---|---|---|
| `botfn-bloqueio-pedido-remocao` | `notificacao:emitir_ui` | mostrar e fechar o aviso do pedido; avisar quem pediu |
| | `usuario:read_nome` | nome de quem pediu (sem ele, o aviso diz "Uma pessoa da equipe") |

Os dois agentes usam o **mesmo papel**: a plataforma só deixa fechar o aviso que o próprio time emitiu.

**Risco: baixo.** Não lê dado de paciente, não envia nada para fora, não muda a agenda. Age sozinho a cada pedido.

## Valores da clínica (na instalação)

| Valor | Padrão | O que faz |
|---|---|---|
| `alvo_role` | `administrador` | papel que recebe o aviso como "pode remover qualquer bloqueio". Deve ter `bloqueio:remover_qualquer` |

## Requisitos de versão

| Módulo | Mínimo | Por quê |
|---|---|---|
| agendamento | release 2026.12.5 | publicar os dois eventos do pedido |
| notification-center | release 2026.12.5 | aceitar a pessoa pelo identificador do login (`user_sub`) |
| websocket-server | release 2026.12.5 | entregar na hora pelo identificador do login |
| Central | release com o aviso que fica na tela (fluxo-ideal-central#3774) | sem ela, o desfecho some sozinho |
| agentes | **0.3.131** | versão em que o time foi simulado |

> ⚠️ Com o notification-center anterior, o aviso a quem criou, ao dono e a quem pediu é recusado: só o papel recebe.

## Instalação (Central → Inteligência Artificial → Importar)

1. Confira as versões acima e se a clínica usa a **remoção restrita de bloqueios** (`bloqueio_remocao_restrita`). Sem
   ela não há pedido, e o time fica parado.
2. Importe este `manifest.json` e escolha o papel que vê o aviso.
3. Conceda ao service-account `botfn-bloqueio-pedido-remocao` os dois grants.
4. Confira se os dois agentes estão ligados.
5. Faça um pedido de teste e confira a execução: `avisados` com `criador`, `dono` e `papel` (os que existirem). Recuse o
   pedido e confira `fechado: true` e `avisado: true`.

## Versões

| Versão | O que mudou |
|---|---|
| **1.0** | Primeira versão |
