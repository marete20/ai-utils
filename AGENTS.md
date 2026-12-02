# AGENTS.md — ai-utils

Instrucciones para cualquier agente de IA que trabaje en este repositorio. Todo en castellano.

## Qué es este repo

`ai-utils` es un repositorio público donde se guardan y organizan las utilidades de IA del propietario (cuenta de GitHub `marete20`): **skills** y **servidores MCP**, tanto propios como de terceros, para poder instalarlos con `apm` en el equipo local o en cualquier otro repositorio.

- **De terceros (skills y MCPs):** se obtienen con `apm` (Agent Package Manager) y se declaran en `apm.yml`.
- **Skills propias:** se escriben dentro de este repo en `skills/<nombre-skill>/SKILL.md`.
- **Agente de destino:** OpenCode, que usa el estándar de skills de Claude (`SKILL.md`). Se usa `--target opencode` al instalar, salvo que el usuario pida otro.

## Estructura

```
ai-utils/
├── AGENTS.md          # este archivo
├── README.md          # catálogo de skills y MCPs (debe estar siempre al día)
├── apm.yml            # dependencias de terceros: skills y MCPs
├── apm.lock.yaml      # versiones resueltas (se versiona)
└── skills/
    └── <nombre-skill>/
        └── SKILL.md   # skills propias, una carpeta por skill, sin subcarpetas por categoría
```

La categoría (Planificación, Diseño, Desarrollo…) **solo se refleja en el README**, nunca en carpetas.

## Regla principal: README siempre actualizado

Cada vez que se **instale una skill o un MCP con `apm`**, se **cree una skill propia** aquí, o se **elimine o renombre** cualquiera de ellos, hay que actualizar el `README.md` **en el mismo cambio**. No se da por terminada ninguna de esas tareas sin el README actualizado.

### Formato del README

```markdown
# ai-utils

[Qué es este repo y su objetivo]

## Skills

### <Categoría>   (Planificación, Diseño, Desarrollo, …)

#### <nombre-skill> (externa)
<descripción corta>
**Usar cuando:** <situación en la que conviene usarla>
**Documentación oficial:** <enlace>

#### <nombre-skill>
<descripción corta>
**Usar cuando:** <situación en la que conviene usarla>

## MCPs

### <Categoría>

#### <nombre-mcp> (externo)
<descripción corta>
**Usar cuando:** <situación en la que conviene usarlo>
**Variables de entorno:** <solo los nombres, nunca los valores; omitir si no hay>
**Documentación oficial:** <enlace>
```

Reglas del formato:
- Skills y MCPs van en secciones separadas y, dentro de cada una, agrupados primero por categoría (`###`) y por orden alfabético.
- `(externa)` / `(externo)` solo se añade a lo de terceros, y solo ello lleva el enlace a la documentación oficial.
- Si ninguna categoría existente encaja, se crea una nueva y se avisa al usuario.
- La descripción corta es de una o dos líneas; no se copia la descripción completa del `SKILL.md` ni del registro.

## Flujos de trabajo

### Instalar una skill de terceros
1. `apm install <paquete> --target opencode` (usar `--dry-run` antes si hay dudas).
2. Comprobar que `apm.yml` y `apm.lock.yaml` han cambiado como se espera.
3. Leer el `SKILL.md` instalado para redactar la descripción y el "usar cuando".
4. Añadir la entrada `(externa)` al README, con enlace a la documentación oficial, en su categoría.

### Instalar un MCP
1. Buscarlo con `apm mcp search <texto>` y revisarlo con `apm mcp show <nombre>`.
2. `apm install --mcp <nombre> --target opencode` (con `--transport`, `--url`, `--env`, `--mcp-version` si procede; fijar versión cuando se pueda).
3. Revisar el MCP antes de aceptarlo. **No** usar `--trust-transitive-mcp` sin consultar al usuario.
4. Los secretos van por variables de entorno que define el usuario en su equipo: en `apm.yml` solo se referencia el nombre de la variable, **nunca el valor**.
5. Añadir la entrada `(externo)` a la sección MCPs del README.

### Crear una skill propia
1. Crear `skills/<nombre-skill>/SKILL.md` con su frontmatter (`name`, `description`). El nombre va en minúsculas con guiones.
2. Añadir la entrada al README, sin `(externa)` ni enlace.

### Eliminar o renombrar
Actualizar la carpeta o `apm.yml` y el README en el mismo cambio.

## Convenciones

- Idioma: castellano en AGENTS.md, README y documentación. Los nombres de skills y MCPs pueden ir en inglés si así los publica su autor (los externos no se renombran).
- Repo público: **nunca** se versionan secretos, tokens, valores de variables de entorno, `.env`, `.envrc` ni rutas personales.
- Sin licencia por ahora; no añadir `LICENSE` salvo que el usuario lo pida.
- No usar `apm compile` en este repo sin consultar antes: genera archivos `AGENTS.md` y podría sobrescribir este.
- Commits y push solo cuando el usuario lo pida. Mensajes de commit en castellano, en imperativo y breves.
