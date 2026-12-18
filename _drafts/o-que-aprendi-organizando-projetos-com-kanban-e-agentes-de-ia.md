---
title: "O que aprendi organizando vários projetos com um kanban e agentes de IA"
excerpt: "Uma fonte para cada fato, uma fila única de decisão e agentes que só preparam. Regras que funcionaram, e uma que tive de desfazer."
date: 2026-12-23T12:00:00.000Z
tags:
  - ia
  - agentes
  - kanban
  - produtividade
categories:
  - IA aplicada
---

<!-- RASCUNHO: não publicado. Fatos conferidos em ~/.claude/plans/kanban.md e ~/.claude/plans/README.md. Sem dados pessoais. Aguardando OK do João. -->

Toco vários projetos ao mesmo tempo: sites, repositórios, textos. Para não perder o fio, uso uma pasta que funciona como "gerente de projetos" e um quadro kanban local, com o Claude Code como assistente. Depois de algumas semanas, o que mais me ajudou não foi nenhuma ferramenta nova, e sim um punhado de regras. Aqui estão as que funcionaram.

## 1. Cada fato mora em um lugar só

A regra de ouro do meu README: o mesmo fato nunca existe em dois lugares. Quais projetos existem fica em um arquivo; as próximas ações, em outro; o estado do código vem do próprio git, calculado na hora e **nunca escrito à mão**. Os demais lugares apontam, não copiam.

Parece burocracia, mas resolve o problema clássico de documento desatualizado. Se ninguém escreve "12 mudanças pendentes" em prosa, ninguém precisa lembrar de apagar a frase quando virar 3. Há até um comando de verificação que roda antes de cada commit e bloqueia se algo estiver fora do registro.

## 2. Uma fila única de decisão

Tudo o que precisa da minha aprovação vira um cartão no kanban, com link para o arquivo. Um cartão por arquivo a aprovar, marcado como "esperando você". Assim existe **um** lugar para abrir de manhã, em vez de pedidos espalhados em conversas.

No quadro, ações como cancelar, concluir ou aprovar exigem um pop-up de confirmação, e nenhuma tecla de atalho executa uma ação sozinha: atalhos só navegam. Aprendi isso a partir de um susto com uma tecla, e a regra ficou.

## 3. Agentes só preparam

Quando o trabalho é grande ou independente, delego a um agente (outra instância do Claude) que trabalha na pasta do projeto, lê as regras de lá e devolve um resumo curto. A divisão que adotei:

- **Agentes:** rascunho, pesquisa, checagem, edição local com commit local.
- **Eu, com o assistente principal:** decisões, calendário, mensagens, navegador, dados pessoais e o `git push`.

O princípio é que cada recurso exclusivo (o navegador, o acesso ao WhatsApp, o calendário) tem **um** responsável por vez. Dois agentes mexendo no mesmo navegador é receita para confusão.

## 4. Agente custa: nem tudo compensa

Um agente começa do zero: precisa receber de novo o contexto e só retoma a conversa dele se eu mandar uma mensagem de volta. Concluí que vale a pena para tarefas independentes e pesadas (mais de umas 20 chamadas de ferramenta, ou muita saída), e **não** para algo que cabe em uma a cinco chamadas. Para medir isso, cada agente, correção e decisão vira uma linha em um arquivo de métricas, revisado a cada fim de sprint.

## 5. Sprint alinhada ao limite do plano

Minha sprint começa na sexta, quando o limite semanal do plano renova, e termina na quinta. Ao fechar, as tarefas feitas e canceladas vão para um arquivo da sprint; as abertas de prioridade P1 e P2 passam para a próxima; nada é apagado. Toda alteração de tarefa entra em um log e dá para **desfazer** a última (a tecla `z` no quadro).

## 6. Regra que tive de desfazer

Nem tudo acertei de primeira. Tive um quadro separado por projeto e, em 13/11, removi: era mais manutenção do que valor, porque o quadro geral com filtro por projeto já resolvia. Também revi a decisão sobre agentes mais de uma vez, ora usando-os mais, ora menos, conforme o custo e a necessidade. Escrever as regras com data ajuda a lembrar que elas são decisões, não verdades.

## O que levo disso

Organização com IA se parece menos com mágica e mais com boa gestão de equipe: fonte única, fila de decisão clara, papéis bem definidos e medir o custo do que se delega. A diferença é que a "equipe" lê o README todo dia e esquece tudo no dia seguinte, o que obriga a deixar tudo escrito num lugar certo. No fim, isso beneficia também o humano.
