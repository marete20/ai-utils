# ai-utils

Repositorio público donde guardo y organizo mis utilidades de IA: **skills** y **servidores MCP**, tanto propios como de terceros. Las de terceros se obtienen con [apm](https://microsoft.github.io/apm) (Agent Package Manager) y se declaran en `apm.yml`; las propias viven en `skills/`. El agente de destino es OpenCode.

## Skills

### Planificación

#### grill-me (externa)
Entrevista exhaustiva para afinar un plan o un diseño. Es un atajo que invoca `grilling`.
**Usar cuando:** quieras poner a prueba un plan o una idea antes de ejecutarla.
**Documentación oficial:** https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me

#### grill-with-docs (externa)
Como `grill-me`, pero además va documentando el modelo de dominio (glosario y ADRs) durante la entrevista. Invoca `grilling` y `domain-modeling`.
**Usar cuando:** estés diseñando algo nuevo y quieras dejar por escrito la terminología y las decisiones a la vez.
**Documentación oficial:** https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs

#### grilling (externa)
Interroga al usuario por rondas sobre un plan, una decisión o una idea, con una respuesta recomendada para cada pregunta, hasta llegar a un entendimiento compartido. Es la base de `grill-me` y `grill-with-docs`.
**Usar cuando:** quieras estresar tu razonamiento sobre una decisión; también se activa con frases tipo "grill".
**Documentación oficial:** https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling

### Diseño

#### domain-modeling (externa)
Construye y afina el modelo de dominio del proyecto: cuestiona términos, mantiene `GLOSSARY.md` y registra ADRs cuando la decisión lo merece.
**Usar cuando:** se discuta la terminología del código, o haya que escribir o editar el glosario o un ADR.
**Documentación oficial:** https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling

### Desarrollo

#### code-review (externa)
Revisa los cambios desde un punto fijo (commit, rama, tag) en dos ejes paralelos: cumplimiento de los estándares del repo y fidelidad a la especificación o issue de origen.
**Usar cuando:** quieras revisar una rama, una PR o el trabajo en curso antes de integrarlo.
**Documentación oficial:** https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review

## MCPs

_Todavía no hay MCPs._
