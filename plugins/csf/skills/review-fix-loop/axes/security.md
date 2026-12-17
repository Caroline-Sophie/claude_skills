# Security axis

Find ways an attacker gains control or information through the diff. Every finding carries an attack scenario: who sends what, and what they gain.

Work from the threat model. When your house rules hold none, derive one from the code in three lines before walking the diff: the privilege the code runs with, the input that reaches it from outside its trust boundary, and how callers are authenticated.

- An entry point (route, RPC method, stream, command, message handler) missing authentication or authorization, or with a check that can be bypassed.
- A state-changing request that a third-party page can make a browser send, or an origin policy looser than the callers need.
- Outside input reaching a filesystem path (traversal, symlinks), a shell or process argument, a query, a template, or a deserializer without validation.
- Unbounded allocation or work driven by outside input.
- Secrets (passwords, tokens, session ids, keys) in logs, errors, responses, or the repo.
- Unescaped rendering of outside strings in a UI or a terminal.
- A weakened default: verification switched off, permissions widened, a homemade replacement for a vetted crypto primitive.
