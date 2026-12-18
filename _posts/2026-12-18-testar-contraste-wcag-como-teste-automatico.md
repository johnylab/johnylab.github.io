---
title: "Testar contraste de cores como teste automático (sem abrir o navegador)"
excerpt: "O mínimo de contraste do WCAG é uma conta, e conta cabe num teste unitário. Como transformei as cores de uma interface em uma verificação que falha sozinha quando alguém estraga."
date: 2026-12-18T12:00:00.000Z
tags:
  - acessibilidade
  - testes
  - python
  - qa
categories:
  - QA e automação
---


Acessibilidade costuma virar checklist que alguém lembra de olhar "antes de entregar". O problema é que cor muda o tempo todo: um ajuste de tema, um tom de verde que "ficou mais bonito", e o texto passa a ser difícil de ler para muita gente. Olhar a tela não resolve: a diferença entre passar e reprovar é pequena demais para o olho.

A boa notícia é que contraste não é opinião. O WCAG define uma razão numérica entre duas cores, e o mínimo para texto normal (nível AA) é **4,5:1**. Uma conta pode virar teste.

## A conta

A razão de contraste usa a **luminância relativa** de cada cor: converte cada canal RGB para a escala linear e pondera pelos pesos do olho humano. Depois divide a mais clara (+0,05) pela mais escura (+0,05). Em Python, sem biblioteca nenhuma:

```python
def luminancia(cor):
    h = cor.lstrip("#")
    if len(h) == 3:
        h = "".join(c * 2 for c in h)
    canais = [int(h[i:i + 2], 16) / 255 for i in (0, 2, 4)]
    r, g, b = [c / 12.92 if c <= 0.03928 else ((c + 0.055) / 1.055) ** 2.4
               for c in canais]
    return 0.2126 * r + 0.7152 * g + 0.0722 * b

def razao(a, b):
    x, y = sorted((luminancia(a), luminancia(b)), reverse=True)
    return (x + 0.05) / (y + 0.05)
```

Para ter um ponto de referência: preto sobre branco dá 21:1. O cinza `#777777` sobre branco, tom comum para texto secundário, dá **4,48:1**, a centésimos de passar, e **reprova**. Já `#767676` dá 4,54:1 e passa. Você não vê a diferença, mas a conta vê.

## O teste

Meu [framework de kanban](https://github.com/johnylab/kanban-core-py), de código aberto, guarda as cores em um arquivo de tokens CSS (variáveis como `--text`, `--muted`, `--card`), com um bloco para o tema claro e outro para o escuro. O teste lê esse arquivo com uma expressão regular, monta os dois temas e verifica combinações:

- cada cor de texto (normal, secundário, destaque, erro, aviso, sucesso) sobre cada fundo (página, coluna, cartão): **mínimo de 4,5:1**;
- a borda de controles sobre o cartão: **mínimo de 3:1**, que é o critério do WCAG para componentes de interface;
- o texto do botão principal sobre a cor do botão;
- um teste extra que garante que o tema escuro é realmente escuro, já que esse foi o pedido original.

Cada combinação roda em um `subTest`, então, quando falha, a mensagem diz exatamente qual (tema, token e fundo) quebrou. Hoje a pior combinação de texto no tema claro tem 4,64:1 (o destaque sobre a coluna) e, no escuro, 6,50:1, ou seja, a margem do claro é pequena.

## O que isso me deu

1. **Pegou o que eu não via.** Ao rodar a tabela inteira, dois tons do tema claro (o verde de sucesso e o amarelo de aviso) reprovavam. O histórico do repositório tem um commit só para corrigi-los ("tema claro: success e warning com contraste AA").
2. **Vira regressão.** Se alguém trocar uma cor e o contraste cair, a suíte falha, sem ninguém precisar lembrar.
3. **É rápido.** Roda em milissegundos, não precisa de navegador, Selenium nem captura de tela, e funciona em CI.

## Os limites

Isso não substitui teste com leitor de tela, navegação por teclado ou o olhar de quem usa. Contraste é uma parte pequena e **mensurável** da acessibilidade, e é exatamente por ser mensurável que vale automatizar. O restante continua exigindo gente.

Se você já tem tokens de cor em um arquivo, o custo para copiar essa ideia é de umas 50 linhas.

O teste completo está em [`tests/test_contraste.py`](https://github.com/johnylab/kanban-core-py/blob/main/tests/test_contraste.py).
