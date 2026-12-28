---
layout: post
title: O carrier preso no synchronized
date: 2026-10-05
tags:
  - Virtual Threads (Loom)
  - Java 25
excerpt: 'Do Java 17 ao 25, com virtual threads: CPU de 100 para 30 mcores, memória de 1,3 GB para 900 MB e um synchronized que parou de prender o carrier.'
---

Levamos os microsserviços do Java 17 ao Java 25 LTS e passamos para virtual threads o trabalho que bloqueia.

Virtual thread só compensa se soltar o carrier quando bloqueia. O carrier é a thread de plataforma em que a virtual thread está montada. No Java 21, entrar num bloco `synchronized` prendia a virtual thread a esse carrier. Se, dentro do bloco, ela espera rede ou outra thread, o carrier não volta ao escalonador: sobra virtual thread parada e thread de plataforma ocupada, e a latência não cai o quanto o modelo promete.

O JEP 491, entregue no JDK 24 e incluído no Java 25 LTS, remove o pinning causado por `synchronized`: a virtual thread adquire e solta o monitor sem prender o carrier. `Object.wait()` dentro do `synchronized` também solta o carrier. Não foi preciso trocar o monitor por `ReentrantLock`. O que ainda prende o carrier é chamada nativa, ou uma função de fora da JVM que volta para o Java e bloqueia.

O código nem precisou mudar: continua um monitor em volta de uma chamada que bloqueia. No Java 21, `chamar()` segura o carrier; no 25, ele fica livre durante a espera.

```java
synchronized (lock) {
    cliente.chamar();
}
```

No Java 21, esta flag imprimia a pilha do ponto em que o carrier ficava preso. Ela saiu no Java 24, junto com a correção que o Java 25 já traz.

```text
-Djdk.tracePinnedThreads
```

No Java 25, o evento JFR abaixo vem ligado por padrão, com limite de 20 ms. Ele aponta o que ainda prende, que é código nativo, não o `synchronized`.

```text
jdk.VirtualThreadPinned
```

Depois da migração, a CPU média caiu de 100 para 30 mcores e a memória, de 1,3 GB para 900 MB. O resultado é do pacote: a JVM nova e as virtual threads entraram juntas.
