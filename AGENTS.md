# Working on yachiyo

The README explains how the stack works. These are the rules that are easy to
break without noticing.

- This repository is public. Never commit `.env`, keys, tokens, or anything
  `setup.sh` renders. Edit the `*.tmpl` file, not its output.
- `renovate.json`, `ops/update.sh` and `ops/install.sh` are byte-identical in
  yaito3014/iroha, yaito3014/kaguya and yaito3014/yachiyo. Make the same change
  in all three. Stack-specific behavior goes in `ops/stack.sh`.
- Merging to `main` deploys: the host pulls it the next night. If a change needs
  manual steps on the host, put `[manual-deploy]` in the commit message;
  `ops/update.sh` reads commit messages, not PR descriptions.
- A change to `*.tmpl`, `.env.example` or `setup.sh` is always deployed by hand,
  and holds back every commit merged after it until then.
- A new required `.env` variable goes in `.env.example` and in `setup.sh`'s
  checks.
- Every other stack signs in through this Authentik. After changing a provider
  or blueprint, check the sign-ins that use it: Headscale and the live panel on
  iroha, Lore and memory-mcp on kaguya.
- Merge a Postgres major bump only when Authentik's configuration docs list that
  version as supported. Until then leave the Renovate PR open: closing it makes
  Renovate stop offering that version.
- `authentik/blueprints/memory.yaml` lists the ChatGPT connector's callback URL,
  which is unique to each connector. A recreated connector needs its new URL
  there.
