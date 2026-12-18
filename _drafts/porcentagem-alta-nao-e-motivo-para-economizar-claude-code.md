---
title: "Porcentagem alta não é motivo para economizar: como monitoro meu consumo no Claude Code"
excerpt: "90% do limite com 10 minutos para o reinício está ótimo; 40% com quatro dias pela frente pode não estar. Um monitor pequeno compara o ritmo de uso com o tempo que falta."
date: 2026-12-21T12:00:00.000Z
tags:
  - ia
  - claude-code
  - custos
  - python
categories:
  - IA aplicada
---

<!-- RASCUNHO: não publicado. Fatos conferidos em claude-code-usage-monitor (README.md, hooks/usage.py, comando simulate). Aguardando OK do João. -->

O plano do Claude Code tem dois limites que andam juntos: uma janela de 5 horas e uma de 7 dias. A tela mostra quanto você já usou de cada uma, em porcentagem. O problema é que a porcentagem sozinha engana.

Se você gastou 90% da janela de 5 horas e faltam 10 minutos para ela reiniciar, está tudo bem: o limite vai renovar antes de pesar. Já 40% da semana com quatro dias pela frente pode ser alerta, dependendo de quando você começou a contar. O que importa é o **ritmo** comparado com o **tempo que falta**.

Por isso escrevi, para mim, um monitor pequeno. Está no GitHub como [claude-code-usage-monitor](https://github.com/johnylab/claude-code-usage-monitor), só com a biblioteca padrão do Python, sem acesso à rede: nada sai da máquina.

## A ideia: projetar até o reinício

O monitor lê os limites que a *status line* do Claude Code envia (a faixa de status do terminal), calcula quanto da janela já passou e projeta onde você estaria no reinício se mantivesse o ritmo. Dessa conta sai um destes quatro níveis:

| Nível | Significado |
|---|---|
| NORMAL | no ritmo de terminar dentro do limite |
| FOLGA | sobra de capacidade perto do reinício; boa hora para o trabalho adiado |
| ATENCAO | o ritmo pode esgotar o limite bem antes do reinício |
| ECONOMICO | o ritmo esgota o limite muito antes do reinício |

Em vez de uma porcentagem fixa, o que decide é a **espera prevista**: quanto tempo você ficaria sem poder usar antes do reinício. Os limiares são constantes no topo do `usage.py`. Na janela de 5 horas, 1h30 de espera já é ATENCAO e 3 horas é ECONOMICO; na semana, 12 e 24 horas.

Dá para testar as regras sem esperar nada, com o comando `simulate`. Rodei três cenários:

- **Sessão a 90%, faltando 10 minutos** (semana a 40%, faltando 4 dias): NORMAL. Projeção de 93% no reinício; a espera prevista é zero.
- **Sessão a 40% com 4 horas ainda por vir:** ATENCAO. Passou só 1 hora de 5 e já gastei 40%; no mesmo ritmo, teria 200% no reinício e ficaria 2h30 parado.
- **Sessão a 30% faltando 30 minutos, semana a 50% faltando 1 dia:** FOLGA. É o momento de puxar aquela tarefa que eu estava adiando, porque a capacidade vai renovar sem ter sido usada.

## O nível entra na conversa

A parte que mais me interessa é que o nível não fica só no meu terminal. Um *hook* (um script que o Claude Code roda em certos momentos, no início da sessão e a cada mensagem) injeta o nível dentro da própria conversa, junto com o custo, os tokens e o uso de contexto **daquela sessão**. Assim o assistente se calibra: em ECONOMICO, o texto injetado pede respostas curtas, leituras só de trechos e nada de subagentes; em FOLGA, sugere as tarefas que eu tinha adiado.

O hook só escreve quando vale a pena, para não gastar tokens com aviso repetido. Há também um cuidado de medição: o limite do plano é da **conta**, compartilhado por todas as sessões abertas, enquanto custo e tokens são exatos por sessão. O monitor mantém as duas medidas separadas e avisa quando há outras sessões ativas.

## Limites e revisão

Uma vez por semana, o comando `analyze` olha o histórico gravado e pergunta se os alertas estavam bem calibrados. Isso importa porque os limiares nasceram do **meu** uso: se o seu padrão é diferente, ajuste as constantes antes de confiar nos níveis. Outros limites, sem rodeio:

- Depende de campos que a status line envia hoje (`rate_limits`, `cost`, `context_window`); se mudarem, precisa de ajuste.
- Não tem testes automatizados ainda; o `simulate` é a conferência manual.
- Na extensão do VS Code, que não executa a status line, só dá para ler tokens por sessão, sem porcentagem do plano nem dólares.

## O que levei disso

Olhar o ritmo, e não o número solto, evita economizar no fim da janela sem necessidade e ajuda a usar a folga de propósito. E, como toda métrica, só serve se alguém conferir de tempos em tempos se os alertas ainda fazem sentido.

A instalação está no README: copiar os scripts para `~/.claude/hooks/` e registrar a status line e os hooks no `settings.json`. É um projeto comunitário, sem vínculo com a Anthropic.
