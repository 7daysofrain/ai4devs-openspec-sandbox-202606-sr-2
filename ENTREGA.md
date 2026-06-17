## PARTE A
## *Micro-tarea:*
Arreglar estilado del widget de Judgme en un proyecto existente.

Es un proyecto sobre el que ya estoy trabajando con IA. Se trata de una tienda Shopify con un template Symmetry que estoy custommizando en base a unos diseños en Figma.

Parto de un figma un tanto vago en Jira:

(Reseñas]) Estilos
[] Botones cuadrados
[] Imagenes cuadradas
[] Si podemos ponerle el mismo estilo de tipografia que los botoens de la web genial
[] El enlace que adjunto en la captura de abajo, en color negro

[Image de referencia]


## *Pilar 1 — Herramienta:* ¿Cuál eliges?
Actualmente estoy usando Claude Code. Básicamente estoy evaluandola frente a otras que tengo de pago (Codex y Github Copilot). Seleccione el modelo Opus 4.8. De nuevo simplemente porque la subscripción con el uso que le doy, puedo usar el modelo más potente. Pero si tuviera restricciones de tokens probablemente usara Opus para la planificación y Sonnet para la ejecución.

## *Pilar 2 — Contexto:* ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…)

En este caso tengo un CALUDE.md con:
- Estructura del proyecto
- Golden Rules
- Quick facts
- Where to find what (que es un indice de la carpeta docs, donde tengo instrucciones) y información detallada de temas determinados

| If you're doing…                                                                          | Read                                                           |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Identifying which theme to target, CLI sync model, going-live flow                        | [`docs/store-and-themes.md`](docs/store-and-themes.md)         |
| Daily commands, branch model, PR/pull flow, hot reload                                    | [`docs/workflow.md`](docs/workflow.md)                         |
| MCPs, prettier config, theme-check, editor setup, git conventions                         | [`docs/tooling.md`](docs/tooling.md)                           |
| Translating a Figma frame to Liquid (tokens, components, pages, icons)                    | [`docs/design-system.md`](docs/design-system.md)               |
| Building a new section/block from a Figma component (workflow, token rules, verification) | [`docs/building-sections.md`](docs/building-sections.md)       |
| Giving a specific collection a bespoke marketing page (alternate template recipe)         | [`docs/bespoke-collections.md`](docs/bespoke-collections.md)   |
| Symmetry-specific patterns and known quirks                                               | [`docs/symmetry-conventions.md`](docs/symmetry-conventions.md) |

El CLAUDE.md lo mantiene el agente bajo mis instrucciones
Los docs debería ir actualizándolos según el proyecto va avanzando (por ejemplo el design system)

También tengo instaladas en el proyecto skills de Shopify y MCP de Figma, playwright y devtools

## *Pilar 3 — Prompt:* ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…)

La estructura y reglas las suelo tener siempre en los docs y en la golden rules asi que el prompt simplemente indico intención:

```
❯ I need some styling in the judge.me widget we are using in the product page and reseñas page:
- I need the images to have squared corners
- The buttons like "Escribir una reseña" should have the same styles that the web (.btn class)
- The link in the product should be black [Image #1]
```
Pedí un plan y luego lo ejecuté

## *Resultado:* ¿Funcionó a la primera o tuviste que iterar?
Al ser un poco raro y no poder aplicar el sistema de diseño directamente por ser un plugin falló al estilar uno de los dos botones y tuve que pedir que lo solucionara:
```
 In the reseñas page I still see the button without arrow and the link is not --body-text-color [Image #2]  
```

Probablemente tendría que haber sido mas explicito sobre los botones que quería estilar ya que simplemente le comenté la localización y fue un poco vaga

## Parte B: OpenSpec

```
7daysofrain@Metis ai4devs-openspec-sandbox-202606-sr-2 % openspec --version
1.4.1
7daysofrain@Metis ai4devs-openspec-sandbox-202606-sr-2 % ls -R openspec 
changes         config.yaml     specs

openspec/changes:
archive

openspec/changes/archive:

openspec/specs:
7daysofrain@Metis ai4devs-openspec-sandbox-202606-sr-2 % 


```
