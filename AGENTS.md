# SolPlugs — instructions for agents

## CI workflows
- No release workflow and no secret here (Zee hard rule, Dec 24 2026). Releases go through the central route: AI-Vault `.github/workflows/solplugs-release.yml` builds and stages, the shared-workflows publisher publishes to ZeeCreations/SolPlugs-Releases, the Registrar registers and pushes the board card. Never add a token or a publish workflow to this repo.
