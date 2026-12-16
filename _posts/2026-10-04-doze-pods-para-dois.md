---
layout: post
title: Doze pods para dois
date: 2026-10-04
tags:
  - Profiling
  - EKS
excerpt: Doze pods de 3 GB passaram a 2 de 1,3 GB depois que o filtro saiu da memória e foi para a query. Coube em 1 pod; ficaram 2 por redundância de produção.
---

A API transacional estava em 12 pods, com 3 GB de RAM cada um: 36 GB reservados. O pod caía, e a resposta tinha sido aumentar a capacidade. Não dava para medir como ele caía, porque não se sabia qual operação derrubava.

O profiling no Java já mostrou certos problemas. Não bastou para apontar a operação. O profiling no Datadog deu esse direcionamento: o endpoint que gerava a maior carga contra a API.

Esse endpoint era a tela do gerente. Bastava um F5. A tela carregava a collection inteira em memória para filtrar.

O filtro estava em memória, no lugar da query que vai ao banco. Quando a collection voltava, já tinha sobrecarregado o banco. O pod então tentava deserializar tudo e morria.

O formato abaixo não é a linha que estava no ar. É o filtro correndo depois que o banco já devolveu a collection:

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

Localmente não havia massa para simular esse volume. Em produção, o F5 bastava, e o estrago era enorme para um filtro fora da query. Com o filtro na query, a API passou a caber em 1 pod de 1,3 GB. Ficaram 2 por redundância de produção, com 2,6 GB reservados. O OutOfMemory parou.

| | Antes | Depois |
| --- | --- | --- |
| Pods | 12 | 2 |
| RAM por pod | 3 GB | 1,3 GB |
| RAM reservada | 36 GB | 2,6 GB |

O filtro em memória foi substituído por uma query no banco. Assim, coube em 1 pod; a produção ficou com 2 por redundância.
