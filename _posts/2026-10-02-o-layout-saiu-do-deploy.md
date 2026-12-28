---
layout: post
title: O layout saiu do deploy
date: 2026-10-02
tags:
  - Autonomia Operacional
excerpt: A operação publica layouts de notificação sem alteração de código nem deploy; o motor substitui as variáveis do modelo.
---

Mudar um documento de notificação levava semanas. O layout era código, num pacote só e sem branches efêmeras, e o pedido entrava na fila com outras demandas prioritárias.

As variáveis já existiam. Só que quem montava o layout era o dev, e assim elas faziam pouco sentido: qualquer mudança no texto continuava passando por ele.

O que mudou foi quem publica. O motor passou a tratar o layout como dado: a operação publica o modelo, e o motor lê, substitui as variáveis e gera o arquivo. Trocar um parágrafo deixou de exigir commit.

Esse modelo publicado guarda marcadores no lugar do texto que muda:

{% raw %}
```text
Prezado {{nome}},
sua notificação vence em {{vencimento}}.
```
{% endraw %}

O motor percorre esses marcadores, troca cada um pelo valor e gera o arquivo. O que fica no código é essa troca. O modelo, não.

{% raw %}
```java
String texto = modelo
    .replace("{{nome}}", nome)
    .replace("{{vencimento}}", vencimento);
gerarArquivo(texto);
```
{% endraw %}

Hoje a operação publica o layout e o motor faz o resto.
