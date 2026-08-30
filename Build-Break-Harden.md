# Build · Break · Harden

[English](#english) · [Español](#español)

## English

This is a decision loop, not decoration.

| Phase | Ask | Produce | Stop when… |
| --- | --- | --- | --- |
| **Build** | What is the smallest useful outcome? | A brief, a thin implementation, or a testable sketch | Someone can observe the intended result |
| **Break** | Which assumption could make this unsafe or useless? | Authorized tests, edge cases, and failure evidence | The important uncertainty is visible |
| **Harden** | What does the evidence tell us to improve? | Safer defaults, clearer docs, tests, and a recorded decision | The next person can repeat the result |

**Boundary:** breaking means challenging assumptions in systems you own or are
authorized to test. It never means ignoring consent, scope, privacy, or law.

## Español

Esto es un ciclo de decisión, no decoración.

| Fase | Pregunta | Produce | Termina cuando… |
| --- | --- | --- | --- |
| **Build** | ¿Cuál es el resultado útil más pequeño? | Un brief, una implementación mínima o un boceto verificable | Alguien puede observar el resultado previsto |
| **Break** | ¿Qué suposición podría hacerlo inseguro o inútil? | Pruebas autorizadas, casos límite y evidencias de fallo | La incertidumbre importante queda visible |
| **Harden** | ¿Qué debemos mejorar según las evidencias? | Opciones más seguras, documentación clara, pruebas y una decisión registrada | La siguiente persona puede repetir el resultado |

**Límite:** romper significa cuestionar suposiciones en sistemas propios o para
los que existe autorización. Nunca significa ignorar el consentimiento, el
alcance, la privacidad o la ley.
