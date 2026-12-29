---
name: plantuml-diagrams
description: PlantUML diagrams from source evidence — class diagrams and package dependency maps with UML stereotypes and tier grouping. Use when asked to create, update, or review .puml files, or to document code structure and dependencies as diagrams.
---

Draw every arrow from **evidence**: each dependency traces to an import, a signature, or a build file you actually read. Match the requested scope (see Diagram scopes below).

Diagrams live in `docs/diagrams/`: write every generated `.puml` file there, creating the directory if missing.

## Steps

1. **Map the dependencies.** Grep import statements per package, then read what each import is used for: public signature, private field, local variable, documented seam. Check build files for module-level dependencies. Groovy gotcha: no modifier means public; only `@PackageScope` makes a member package-private, so a "package-private" comment without the annotation is still public.
   Done when: every edge traces to a file and line you read.
2. **Classify each edge** with a stereotype from the table below and put it on the arrow label: `A ..> B : <<import>> reason`. Add a legend note defining the stereotypes used.
   Done when: every `..>` arrow carries a stereotype and the legend is present.
3. **Apply the layout practices** below.
   Done when: direction is set, same-tier packages sit in `together` blocks, and dead skinparams are removed.
4. **Verify every file.** Run `-checkonly`, then render to SVG in a temp directory outside the repo and grep the SVG for the expected package names and stereotypes.
   Done when: every file sits in `docs/diagrams/`, passes `-checkonly`, and its SVG contains the expected elements.

## Reference

### Dependency stereotypes

| Stereotype | Meaning | Evidence in source |
|---|---|---|
| `<<import>>` | Supplier types in the client's public API | public method/constructor signatures, superclass, implemented interface |
| `<<access>>` | Supplier types used only inside the implementation | private fields, local variables, documented test seams |
| `<<use>>` | Runtime-only dependency | HTTP calls, messaging — no compile-time types |

`..|>` (realization) and `-->` (association) already carry standard UML meaning; add stereotypes to the `..>` dependency arrows.

### Diagram scopes

- **Full-module class diagram**: `package` blocks with classes and members, all relationships.
- **Per-package diagram**: the package's own classes at top level; each connected package as an interface stub — `interface "com.example.ast" as ast_pkg <<package>>` — with arrows following the real dependency direction.
- **Packages-only map**: empty `package "..." as alias` declarations and dependency arrows, no classes.

### Layout practices

- `left to right direction` at the top for horizontal flow.
- `together { ... }` around packages of one architectural tier so they align side by side; name the tier in a comment, and reorder declarations so same-tier packages are adjacent first.
- `set separator none` hides the field/method separator lines in class boxes.

### Verification

Use the project's own PlantUML jar — the binary artifact, not the `-sources` jar:

```bash
JAR=$(find ~/.gradle/caches -name "plantuml-mit-*.jar" ! -name "*sources*" ! -name "*javadoc*" | head -1)
java -jar "$JAR" -checkonly diagram.puml
```

Render to SVG in a temp directory and grep it for the expected names; render artifacts stay out of the repo.
