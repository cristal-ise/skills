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

- `set separator none` hides the field/method separator lines in class boxes.
