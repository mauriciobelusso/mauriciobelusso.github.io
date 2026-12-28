---
layout: post
title: Doze pods para dois
date: 2026-10-04
tags:
  - Profiling
  - EKS
excerpt: Um F5 na tela do gerente carregava a collection inteira em memória. Com o filtro na query, a API voltou de 12 para 2 pods.
---

A API transacional rodava em 2 pods. Quando eles começaram a cair, subimos para 12, de 3 GB cada, para segurar a produção enquanto isolávamos o tráfego e procurávamos a causa.

O profiling Java expôs o problema de memória, e o Datadog apontou o endpoint responsável pela maior carga contra a API.

Esse endpoint era a tela do gerente. Bastava um F5 para a tela carregar a collection inteira em memória e filtrá-la. O filtro em memória, em vez de fazer parte da query, era a causa raiz.

Quando a collection voltava, o pod tentava desserializar tudo e morria.

Simplificando, o filtro rodava depois que o banco já tinha devolvido tudo:

```java
List<Registro> todos = repositorio.buscarTodos();
return todos.stream()
    .filter(registro -> registro.aceita(filtro))
    .toList();
```

O mesmo filtro, colocado na query, não traz essa collection para o pod:

```java
return repositorio.buscar(filtro);
```

Localmente não havia massa para simular esse volume. Em produção, o F5 bastava para reproduzir o problema. Com o filtro na query, o OutOfMemory parou e a API voltou para 2 pods de 3 GB. Cada um usa 1,3 GB. Um já daria conta; o segundo é redundância.

| | Antes | Depois |
| --- | --- | --- |
| Pods | 12 | 2 |
| RAM reservada por pod | 3 GB | 3 GB |
| RAM reservada total | 36 GB | 6 GB |
| RAM em uso total | — | 2,6 GB |
