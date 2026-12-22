> **独立维护 / Independently maintained:** 本仓库继续作为独立项目维护（Motiquies 组织发布资产镜像），用于承载锁定素材与历史快照；说明见[迁移协作仓库整合说明](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/MIGRATION-REPO-INTEGRATION.md)与[仓库总览与归档说明](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/LEGACY-REPOSITORIES.md)。  
> This repository continues to be maintained independently as the Motiquies organization release asset mirror for locked assets and historical snapshots. See the [integration guide](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/MIGRATION-REPO-INTEGRATION.md) and the [repository overview](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/LEGACY-REPOSITORIES.md).

# Motiquies release assets

This repository stores binary assets and full historical snapshots referenced by the text-only Motiquies repositories. Source code, locks and documentation stay in the corresponding repositories.

## Release `migration-354bf6af`

Complete tracked snapshot of the migration collaboration repository at commit `354bf6af8d186d7b154c8423cbafa3e9a28a7349` (archived at `Motiquies/migration-collab-repo`), plus the four locked PNG inputs used by the public rebuild:

| Asset | Purpose | SHA-256 |
| --- | --- | --- |
| `migration-collab-repo-354bf6af.zip` | Full tracked-file snapshot (no Git history) for historical configs and full-snapshot files | `0b39619a13f899f75da520845b486a5d2f758e60b3bfb1d74da7c1dc35749c05` |
| `create-nerfad-icon.png` | Create Nerfad mod icon | `913c53a04c05e10f17851816402ed4a1b2d2cf5e3dcdd523c820373720d37814` |
| `potted-farms-pack.png`, `potted-farms_pack.png` | Potted Farms resource-pack icons | `defddd14fdb19fdc2862c6cb093d61b2a4c1b37d4dbe9ffced1199a772c2c3fe` |
| `trueuuid-banner.png` | TrueUUID rebuild resource entry (46-byte path marker) | `6fe03e95333c56656c890b0d9af48ed98719ced49bbcc190728cb572e224a2e2` |

Usage: in `Motiquies/Motiquies-OpenSource`, run `python -B rebuild/from-upstream/fetch.py <cache-dir>` to download the locked PNGs for local rebuilds. See `docs/MIGRATION-REPO-INTEGRATION.md` there for integration details.
