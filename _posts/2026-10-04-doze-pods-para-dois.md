---
layout: post
title: Doze pods para dois
date: 2026-10-04
tags:
  - Profiling
  - EKS
excerpt: A linha de base era 2 pods. Doze de 3 GB foram contenção temporária até corrigir o filtro em memória; a API estabilizou em 2 pods de 1,3 GB.
---

A linha de base inicial da API transacional era 2 pods. Quando os pods começaram a cair, 12 pods de 3 GB cada (36 GB reservados) foram uma contenção temporária enquanto isolávamos o tráfego e procurávamos a causa raiz.

O profiling Java expôs o problema de memória, e o Datadog apontou o endpoint responsável pela maior carga contra a API.

Esse endpoint era a tela do gerente. Bastava um F5 para a tela carregar a collection inteira em memória e filtrá-la. O filtro em memória, em vez de fazer parte da query, era a causa raiz.

Quando a collection voltava, o pod tentava desserializar tudo e morria.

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

Localmente não havia massa para simular esse volume. Em produção, o F5 bastava para reproduzir o problema. Com o filtro na query, a API estabilizou em 1 pod de 1,3 GB; ficaram 2 por redundância de produção, com 2,6 GB reservados. O OutOfMemory parou.

| | Antes | Depois |
| --- | --- | --- |
| Pods | 12 | 2 |
| RAM por pod | 3 GB | 1,3 GB |
| RAM reservada | 36 GB | 2,6 GB |

O filtro em memória foi substituído por uma query no banco. A API cabia em 1 pod; a produção ficou com 2 por redundância.
