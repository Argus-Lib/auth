# auth — authentication & sessions

> Part of the [Argus](https://github.com/Argus-Lib) security family.

Password hashing (Argon2id), session management, MFA/TOTP, and token issuance. Defends against credential theft, session fixation/hijacking, and token forgery.

Status: **scaffold** — directory convention + threat model in place; Nodes
reference and language ports to be filled in following [CONTRIBUTING.md](https://github.com/Argus-Lib/.github/blob/main/CONTRIBUTING.md).

## Layout (per-language, shared spec)

```
auth/
├── spec/vectors/   # language-neutral tests
├── node/           # reference impl to build here
├── python/ go/ rust/ php/ ruby/ java/ cpp/ zig/   # ports to match spec/vectors
```

## Reference material

See the [captcha](https://github.com/Argus-Lib/captcha/) token model and [csrf](https://github.com/Argus-Lib/csrf/) constant-time patterns for reusable crypto conventions.

## Threat model (to complete)

| Threat | Planned defense |
|---|---|
| … | … |

## License

Apache-2.0.

## Implementation status

🚧 **Scaffold.** Directory convention and threat model are in place. The Node
reference (`node/`) exposes a private package `@argus-lib/auth` awaiting the first
implementation; language ports (`python/ go/ rust/ php/ ruby/ cpp/ java/ zig/`)
will mirror it once `spec/vectors` is defined. Contributions welcome — see
[CONTRIBUTING.md](https://github.com/Argus-Lib/.github/blob/main/CONTRIBUTING.md).
