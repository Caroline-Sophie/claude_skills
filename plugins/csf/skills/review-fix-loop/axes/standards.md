# Standards axis

Does the diff follow the written standards of your components? Read every standards doc named in your prompt in full before walking the diff, and cite each violated rule as file + section. Leave to tooling what tooling enforces: the loop runs the repo's checks separately.

## Smell baseline

Fowler smells (_Refactoring_, ch. 3). Always `class: judgment`; label each as "possible <smell>". A written rule wins over a smell.

- **Mysterious Name**: a name that hides what the thing does or holds. Rename it.
- **Duplicated Code**: the same logic shape in more than one hunk or file. Extract it.
- **Feature Envy**: a function that uses another type's data more than its own. Move it there.
- **Data Clumps**: the same few fields or params always travel together. Bundle them into a type.
- **Primitive Obsession**: a primitive or string standing in for a domain concept. Give it a type.
- **Repeated Switches**: the same match or if-cascade on one type recurs. One shared map or polymorphism.
- **Shotgun Surgery**: one logical change forces scattered edits. Gather what changes together.
- **Divergent Change**: one module edited for several unrelated reasons. Split it.
- **Speculative Generality**: abstraction or parameters with no current need. Inline it.
- **Message Chains**: long `a.b().c().d()` navigation. Hide the walk behind one method.
- **Middle Man**: a function or type that only delegates. Call the target directly.
- **Refused Bequest**: an implementer ignoring most of what it inherits. Use composition.
