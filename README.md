# ECS HVAC Toolbox

A private pressure-drop calculator for pipework and ductwork (circular and rectangular), built with FastAPI and deployed to AWS ECS using Terraform. It is designed for UK domestic and non-domestic HVAC work and uses SI units only.

<!-- Current scope, so readers know what is and isn't built yet -->
## Scope (Revision 1)

- Pressure drop only, using Colebrook-White for turbulent flow and 64/Re for laminar flow
- Air (-20 to 50 °C) and water (0 to 100 °C) at atmospheric pressure, from CIBSE Guide C
- Private access: IP allowlist plus API key

<!-- Phase roadmap, updated as each pull request is merged -->
## Phase Roadmap

| Phase | Focus | Status |
|---|---|---|
| 0 | Foundations: repository, CI skeleton, branch protection | In progress |
| 1 | Calculator core: fluids, friction, geometry, registry | Not started |
| 2 | Containers: Dockerfile and local compose | Not started |
| 3 | Terraform foundations: remote state and modules | Not started |
| 4 | ECS deployment and API key auth | Not started |
| 5 | Observability: dashboards, alarms, business metrics | Not started |
| 6 | Well-Architected review | Not started |
| 7 | Bootstrap and destroy scripts | Not started |
| 8 | Dev and platform testing | Not started |
| 9 | Production environment and gates | Not started |
| 10 | Lambda extension design note | Not started |

<!-- Branch and PR process, so the workflow is documented in the repo -->
## Development Workflow

- `main` is protected and only accepts changes through pull requests.
- Each phase is developed on a `phase-N/<name>` branch and merged once CI passes.

## Licence and References

- Air and water property values: CIBSE Guide C
