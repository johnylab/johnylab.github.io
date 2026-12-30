---
title: "Refiz um simulador de urna para funcionar só no navegador"
excerpt: "Um projeto educativo parado desde 2018 perdeu o back-end, o build e os dados externos, e ganhou testes, apuração local e planilha."
date: 2026-12-29T12:00:00.000Z
tags:
  - javascript
  - educacao
  - testes
  - refatoracao
categories:
  - Front-end
draft: true
---

<!-- RASCUNHO do Claude (29/12/2026). Não publicar antes de a Urna 2.0 estar no ar: hoje ela está só na branch local urna-refazer e o endereço público ainda serve a versão antiga. Depois de publicar, incluir o link do simulador e do repositório. Conferir a origem de sons e imagens (o README diz que não é documentada). -->

Eu tinha um simulador de urna eletrônica para treinar o voto em sala de aula, começado em 2018 e nunca terminado. Os cargos e candidatos vinham de um banco de dados na nuvem. Quando fui olhar de novo, o banco não respondia mais, e a urna abria vazia.

É um simulador educativo, sem vínculo com a Justiça Eleitoral, e não serve para eleição de verdade.

## Menos peças

A pergunta foi: o que um simulador de sala de aula precisa mesmo? Não precisa de servidor, de cadastro nem de coletar dados. A nova versão é HTML, CSS e módulos JavaScript, sem dependências e sem etapa de build. Candidatos e totais ficam no armazenamento local do próprio navegador.

## O que ela faz

- número, BRANCO, CORRIGE, CONFIRMA e a tela de FIM, também pelo teclado físico;
- cargos e candidatos editáveis na própria página, com dados de exemplo fictícios;
- importação por planilha (CSV), para quem prepara a lista no Excel ou no Google Planilhas;
- apuração por cargo, com brancos e nulos, e download do resultado.

## O voto não tem ordem

Mesmo em um brinquedo, vale o cuidado: a apuração guarda **só totais**. Não há lista de votos nem como saber quem votou em quê. Isso não torna o simulador sigiloso de verdade (qualquer pessoa no computador abre a tela de apuração), e o texto de ajuda diz isso.

## Regras separadas da tela

As regras da votação ficam em um módulo que não toca na página. Assim dá para testar sem abrir o navegador, só com o testador que já vem no Node:

```js
// Como na urna real, só vale com o campo vazio.
branco() {
    if (fim || branco || numero) return false;
    branco = true;
    return true;
},
```

Na versão antiga, apertar BRANCO com um número digitado deixava a urna travada sem mostrar nada. Essa regra hoje é uma linha e tem teste.

## O que aprendi

Refazer foi mais simples que consertar. Tirar o back-end eliminou a chave pública, a dependência de um serviço que deixou de responder e a preocupação com dado de aluno.
