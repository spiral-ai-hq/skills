---
name: plantuml-d2
description: Writes diagrams as code in PlantUML (sequence, class, component, activity, state, deployment) and D2 (architecture and flow diagrams with containers, shapes, themes and layout engines), then renders them to SVG or PNG from the command line and fixes syntax and layout errors. Use when the user asks for a PlantUML or .puml file, a D2 or .d2 file, a sequence diagram, architecture diagram as code, or wants diagrams rendered for docs, a README or a slide.
---

# PlantUML and D2

Write diagram source that is readable in a diff, then render it to SVG or PNG reliably.

## When to use

- Sequence, class, state or activity diagrams: PlantUML is strongest here.
- Architecture and box-and-arrow diagrams with nested containers: D2 reads well and lays out cleanly.
- Diagrams that must live in a repo and change with the code.

## When not to use

- The target only renders Mermaid (many Markdown hosts render Mermaid natively): write Mermaid instead.
- Pixel-exact hand layout: use a drawing tool.

## Before you start

- Which tool the user wants, or pick: sequence and UML diagrams in PlantUML, architecture in D2.
- Output format (SVG for docs and the web, PNG for slides and chat tools).
- Check the tools are installed: `plantuml -version` (needs Java; Graphviz `dot` is needed for most non-sequence diagrams) and `d2 --version`.

## Workflow: PlantUML

1. Write `diagram.puml`:
   ```
   @startuml
   title Checkout
   actor User
   participant "Web App" as Web
   participant API
   database DB

   User -> Web: Click "Pay"
   Web -> API: POST /orders
   API -> DB: insert order
   DB --> API: id
   alt payment ok
     API --> Web: 201 Created
   else declined
     API --> Web: 402
   end
   @enduml
   ```
2. Render:
   ```bash
   plantuml -tsvg diagram.puml        # writes diagram.svg next to the source
   plantuml -tpng diagram.puml
   # or with the jar:
   java -jar plantuml.jar -tsvg diagram.puml
   ```
3. Useful constructs: `skinparam` for styling, `!theme <name>` for built-in themes, `left to right direction` for layout, `package` and `node` for grouping, `note right of X` for notes. Check the PlantUML language reference for each diagram type's syntax.

## Workflow: D2

1. Write `diagram.d2`:
   ```
   direction: right

   user: User {shape: person}
   cloud: AWS {
     lb: Load balancer
     app: App service
     db: Postgres {shape: cylinder}
     lb -> app
     app -> db: SQL
   }
   user -> cloud.lb: HTTPS
   ```
2. Render:
   ```bash
   d2 diagram.d2 diagram.svg
   d2 diagram.d2 diagram.png            # PNG export uses a headless browser
   d2 --watch diagram.d2 diagram.svg    # live preview while editing
   d2 --layout elk diagram.d2 out.svg   # other layout engine
   d2 --theme 200 diagram.d2 out.svg    # theme by id
   d2 --sketch diagram.d2 out.svg       # hand-drawn look
   ```
   Run `d2 layout` to list installed layout engines and `d2 themes` to list theme ids. PNG and PDF export may download a browser on first use; offline machines need SVG.
3. Useful constructs: containers by nesting `{}`, connections across containers with dot paths (`cloud.app`), `icon:` with an image URL, `style.fill`, `style.stroke-dash`, `classes` for shared styles, `layers` and `scenarios` for multi-step views.
4. Format the source: `d2 fmt diagram.d2`.

## Checks / Common mistakes

- Open the rendered file and look at it. Crossing lines and overlapping labels mean the layout needs `direction`, grouping or a different engine.
- PlantUML errors render as an image with a message; read it rather than assuming success. A blank class diagram usually means Graphviz is missing.
- Quote names with spaces or special characters in PlantUML (`participant "Web App" as Web`).
- In D2, a key defined twice is the same shape; use distinct keys and set `label` to repeat a name.
- Keep labels short; put detail in notes or a legend.
- Commit the source file. Commit the rendered file too only if the host cannot render it.
- Do not paste confidential architecture into public online renderers; render locally.

## Output

The `.puml` or `.d2` source, the rendered SVG or PNG path, and the exact command used to render it.
