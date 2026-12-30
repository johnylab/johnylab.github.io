---
title: "IA rodando no próprio Mac com 16 GB: o que funciona e onde não vale"
excerpt: "Voz, ditado, um modelo de texto e geração de imagem, tudo local. O que deu certo, o que travou e como decido quando usar."
date: 2026-12-29T12:00:00.000Z
tags:
  - ia
  - llm
  - local
  - python
categories:
  - IA aplicada
draft: true
---

<!-- RASCUNHO do Claude (29/12/2026). Não publicar sem o OK do João: revisar o texto em primeira pessoa e os números (vêm das anotações e testes de dez/2026, em um só computador; não são benchmark). -->

Quis saber o que dá para rodar de IA no meu próprio Mac, com 16 GB de memória, sem mandar nada para um serviço externo e sem pagar por chamada. A resposta curta: mais do que eu esperava, desde que a tarefa seja escolhida com cuidado.

## O que ficou de pé

- **Texto para voz:** o modelo Kokoro, com cerca de 340 MB. Ele fica carregado em um pequeno servidor local e, já carregado, começa a falar em menos de um segundo.
- **Voz para texto:** o whisper.cpp com o modelo large-v3-turbo quantizado. Um atalho de teclado grava, transcreve e cola.
- **Modelo de linguagem:** o Ollama com o `qwen3:8b`, de cerca de 5 GB.
- **Imagens:** o FLUX.1 schnell, pelo mflux. Uma imagem de 768 px leva cerca de um minuto.

## Onde a memória manda

O limite aparece rápido. Para texto, fiquei na faixa de 7 a 9 bilhões de parâmetros: um modelo de 12 bilhões travou a máquina. A geração de imagem chega perto de 14 GB no pico, então o script descarrega o modelo de texto antes e eu fecho os programas pesados.

E o texto dentro das imagens sai embaralhado. A saída que uso é gerar só o fundo e escrever o título depois, por código.

## A regra que adotei

Modelo pequeno só onde **o erro é barato** e onde ele recebe **o texto completo**. Aprendi isso medindo: pedi ao modelo local para triar itens olhando apenas o título, e ele acertou 71%. Para o que eu queria, não passou, e não virou parte da rotina.

Parece pouco, mas é o mais útil do experimento: escrever o critério de aceite antes, testar em exemplos que você sabe responder e só então decidir.

## Silêncio também é entrada

Um detalhe do ditado: quando não há fala, o Whisper pode inventar frases. A correção foi simples e sem IA: se o pico do áudio fica abaixo de um nível mínimo, nada é transcrito. Boa parte do trabalho em volta de um modelo é esse tipo de regra comum.

## Para começar

Se você tem um Mac parecido, comece por uma coisa só. O ditado é um bom primeiro passo: o resultado aparece na hora e o erro é fácil de ver.

**Pergunta para você:** que tarefa sua aceitaria um erro de vez em quando?
