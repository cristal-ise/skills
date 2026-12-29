# Class diagrams

Guidelines that apply only when the diagram shows classes and their members. Package-level evidence, dependency stereotypes, layout, and verification rules in `SKILL.md` still apply.

## Member visibility

Groovy gotcha: no modifier means public; only `@PackageScope` makes a member package-private, so a "package-private" comment without the annotation is still public.

## Relationships

`..|>` (realization) and `-->` (association) already carry standard UML meaning; add stereotypes to the `..>` dependency arrows.

## Scopes

- **Full-module class diagram**: `package` blocks with classes and members, all relationships.
- **Per-package diagram**: the package's own classes at top level; each connected package as an interface stub — `interface "com.example.ast" as ast_pkg <<package>>` — with arrows following the real dependency direction.

## Layout
Use these as default layout settings:

- `set separator none` disables automatic namespace or package grouping based on dots (.) in class names.
- `skinparam classAttributeIconSize 0` replaces the default colored icons for visibility modifiers with standard UML text symbols.
- `hide empty members` removes empty attribute and method compartments from class boxes.
- `left to right direction` changes the overall flow of the diagram from vertical to horizontal.
