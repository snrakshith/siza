# Repository structure

Siza contains independent applications, product implementations and imported source snapshots. The structure is intentionally not a unified dependency workspace. This relocation follows the existing [unification plan](../.cursor/plans/unify_sapling_cloud_dac24e26.plan.md) only for snapshot organization; it does not implement the future product promotion or platform integration phases.

## Where to start

- [Products](../products/): Harbor, Kingsmen, Krafta, Loki, MurphUI and Vaulta. Each product retains its existing internal layout and documentation.
- [Portfolio](../portfolio/): 60a-site, Cartiva, Forma, Jotly, Learnova, Relato and the existing school-site Git link.
- [Imported snapshots](../imported/): 20 independent source/specification directories. Open each project's own README or build manifest, when present.
- [Architecture](architecture.md), [product intelligence](product-intelligence.md), [platform direction](platform-direction.md), and [ecosystem diagram](assets/sapling-ecosystem-platform-architecture.png).

## Imported snapshot relocation map

Every path below refers to a complete existing Git subtree, reused without modifying its contents. The intermediate outer archive directories contained only the nested project directory and no sibling tracked files. Similar or overlapping projects remain separate.

| Former project root (relative to repository) | New project root | Tracked entries |
| --- | --- | ---: |
| `original/Cross_Cutting_Capabilities_A_to_R_PDFs/` | [`imported/Cross_Cutting_Capabilities_A_to_R_PDFs/`](../imported/Cross_Cutting_Capabilities_A_to_R_PDFs/) | 18 |
| `original/Product_Intelligence_TypeScript_Monorepo/pi-platform/` | [`imported/pi-platform/`](../imported/pi-platform/) | 25 |
| `original/SaaS_PaaS_TypeScript_18_Packages_Monorepo/saas-paas-capabilities-monorepo/` | [`imported/saas-paas-capabilities-monorepo/`](../imported/saas-paas-capabilities-monorepo/) | 170 |
| `original/app-service-0.1.0/app-service/` | [`imported/app-service/`](../imported/app-service/) | 13 |
| `original/atlas-web-intelligence-platform/` | [`imported/atlas-web-intelligence-platform/`](../imported/atlas-web-intelligence-platform/) | 25 |
| `original/cpg_kubera_documentation_bundle/` | [`imported/cpg_kubera_documentation_bundle/`](../imported/cpg_kubera_documentation_bundle/) | 7 |
| `original/dbaas-platform-typescript/dbaas-platform/` | [`imported/dbaas-platform/`](../imported/dbaas-platform/) | 38 |
| `original/es-toolkit-expanded/` | [`imported/es-toolkit-expanded/`](../imported/es-toolkit-expanded/) | 11 |
| `original/foundation-validation/foundation-validation/` | [`imported/foundation-validation/`](../imported/foundation-validation/) | 15 |
| `original/internal-workflow-paas/` | [`imported/internal-workflow-paas/`](../imported/internal-workflow-paas/) | 36 |
| `original/kubera-typescript-billing-distribution-monorepo/kubera-monorepo/` | [`imported/kubera-monorepo/`](../imported/kubera-monorepo/) | 37 |
| `original/kubernetes-helm-starter-kit/kubernetes-helm-starter-kit/` | [`imported/kubernetes-helm-starter-kit/`](../imported/kubernetes-helm-starter-kit/) | 25 |
| `original/mobile-delivery-paas/mobile-delivery-paas/` | [`imported/mobile-delivery-paas/`](../imported/mobile-delivery-paas/) | 37 |
| `original/notification-paas/` | [`imported/notification-paas/`](../imported/notification-paas/) | 27 |
| `original/react-toolkit-mvp/react-toolkit/` | [`imported/react-toolkit/`](../imported/react-toolkit/) | 41 |
| `original/sapling-business-suite-unified-ui/sapling-business-suite/` | [`imported/sapling-business-suite/`](../imported/sapling-business-suite/) | 143 |
| `original/sapling-cloud-core-services/sapling-core/` | [`imported/sapling-core/`](../imported/sapling-core/) | 22 |
| `original/sapling-cms/sapling-cms/` | [`imported/sapling-cms/`](../imported/sapling-cms/) | 26 |
| `original/sapling-governance/sapling-governance/` | [`imported/sapling-governance/`](../imported/sapling-governance/) | 36 |
| `original/sapling-internal-cloud/sapling-cloud/` | [`imported/sapling-cloud/`](../imported/sapling-cloud/) | 28 |

## Ecosystem documents and assets

| Former path | New path |
| --- | --- |
| `arch.md` | [`docs/architecture.md`](../docs/architecture.md) |
| `p-intelegence.md` | [`docs/product-intelligence.md`](../docs/product-intelligence.md) |
| `pivot.md` | [`docs/platform-direction.md`](../docs/platform-direction.md) |
| `original/Sapling Ecosystem Platform Architecture.png` | [`docs/assets/sapling-ecosystem-platform-architecture.png`](../docs/assets/sapling-ecosystem-platform-architecture.png) |

## Conventions and scope

- Keep project-specific `docs`, source, tests, assets, scripts, manifests, lockfiles and deployment configuration beside their owning project. Do not flatten `apps/` or `packages/` inside standalone workspaces.
- Use lowercase kebab-case for new directory names; imported names are retained where needed for provenance. Avoid adding archive-wrapper directories.
- Do not merge similar implementations or rename npm packages as part of a folder-only change. Future product promotion requires a separate reviewed change.
- Preserve the existing `portfolio/school-site` Git link and product/portfolio trees. The existing Git link has no root `.gitmodules` mapping in the base tree; that pre-existing condition is outside this relocation.
- Consumers of old absolute or repository-relative paths must use the relocation map. Project-internal paths are unchanged. A full build/test and exhaustive external reference audit are required before claiming runtime compatibility.

## Verification

The move is designed around Git object identity: the snapshot subtrees and original document blobs are reused directly, so tracked files, modes and binary contents are preserved. Only navigation documentation and existing plan links are edited. No new workspace or dependency changes are introduced. Before merging, review the Git diff and run the relevant project-level tests and build commands in each affected workspace.
