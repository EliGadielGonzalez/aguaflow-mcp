# Arquitectura C4 de AguaFlow

Este directorio contiene el diagrama C4 de contenedores de AguaFlow en fuente PlantUML y formatos exportados:

- `aguaflow-c4-container.puml` — fuente editable C4-PlantUML.
- `aguaflow-c4-container.png` — imagen para presentación o documentos.
- `aguaflow-c4-container.svg` — imagen vectorial para web.

## Alcance y supuestos

El diagrama integra:

- La metadata MCP/OAuth publicada en este repositorio (`client-metadata.json`).
- La aplicación web completa de `Devocalli/AguaFlow_Web` (`main`, commit `24d1f0a`): frontend React, API Flask, PostgreSQL/Neon, Clerk, Gemini, OpenStreetMap y pagos Tangem/EVM.
- El puente Tangem MCP descrito en el brief del hackatón. Se muestra en naranja discontinuo como **piloto/brief** porque no aparece en las ramas públicas revisadas de `AguaFlow_Web`.

## Regenerar el diagrama

Requisitos: Java 21+, Graphviz y `plantuml.jar`.

```bash
java -jar plantuml.jar -charset UTF-8 -tpng docs/architecture/aguaflow-c4-container.puml
java -jar plantuml.jar -charset UTF-8 -tsvg docs/architecture/aguaflow-c4-container.puml
```

Los `!include` de C4-PlantUML se resuelven desde GitHub, por lo que la regeneración requiere acceso a internet.
