## v1.70.0 - 2026-11-29
### Features
- 5823cdc feat: add cluster IAM members and multiple pod CIDR ranges ([#141](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/141))

## v1.69.0 - 2026-11-21
### Features
- 3f91095 feat: support workload_identity_federation on node groups ([#136](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/136))

## v1.68.0 - 2026-11-20
### Miscellaneous
- 25a5fa3 ci: pin bridgecrewio/checkov-action to major tag v12 ([#140](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/140))

## v1.67.0 - 2026-11-18
### Miscellaneous
- abda249 ci: run semver job only on push to main ([#139](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/139))

## v1.66.0 - 2026-11-17
### Miscellaneous
- 8155a54 build(deps): bump bridgecrewio/checkov-action ([#138](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/138))

## v1.65.0 - 2026-11-14
### Miscellaneous
- 47f43dc build(deps): bump bridgecrewio/checkov-action ([#137](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/137))

## v1.64.0 - 2026-11-04
### Miscellaneous
- 8e78ef8 build(deps): bump bridgecrewio/checkov-action ([#135](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/135))

## v1.63.0 - 2026-11-01
### Bug Fixes
- 2f4fa7e fix(examples): исправление запуска примеров в Yandex Cloud

### Miscellaneous
- 31b26cc Merge pull request [#134](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/134) from terraform-yacloud-modules/fix/examples-required-folder-id

## v1.62.0 - 2026-10-31
### Miscellaneous
- 66bea72 build(deps): bump bridgecrewio/checkov-action ([#133](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/133))

## v1.61.0 - 2026-09-03
### Miscellaneous
- a25cd89 Merge pull request [#122](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/122) from terraform-yacloud-modules/version-1-33
- ea327f3 обновление версии K8S до 1.33

## v1.60.0 - 2026-09-01
### Miscellaneous
- 24cb9d5 build(deps): bump actions/checkout from 6 to 7 ([#117](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/117))

## v1.59.0 - 2026-09-01
### Bug Fixes
- 3176f36 fix: передача folder_id в примере с приоритетом tfvars над YC_FOLDER_ID

### Miscellaneous
- 6dcae84 Merge pull request [#123](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/123) from terraform-yacloud-modules/feature/add-folder-id-tfvars

## v1.58.0 - 2026-09-01
### Miscellaneous
- 06d8c7a build(deps): bump bridgecrewio/checkov-action ([#124](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/124))

## v1.57.0 - 2026-08-29
### Miscellaneous
- 1192b3f build(deps): bump actions/cache from 5.0.5 to 6.1.0 ([#118](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/118))

## v1.56.0 - 2026-08-29
### Miscellaneous
- 090e37a build(deps): bump bridgecrewio/checkov-action from 12 to 12.3114.0 ([#121](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/121))

## v1.55.0 - 2026-07-07
### Features
- ebd4e15 feat: support labels on compute instances via instance_labels in node_groups

### Miscellaneous
- 4602834 Merge pull request [#119](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/119) from udjin10/feat/instance-template-labels

## v1.54.0 - 2026-05-27
### Bug Fixes
- 178c665 fix: subnet_ids

## v1.53.0 - 2026-05-27
### Chores
- 20d5dba chore(release): version v1.51.0 [skip ci]

### Miscellaneous
- ad5bb52 trigger ci build

## v1.51.0 - 2026-05-27
### Chores
- a7fe30e chore(release): version v1.51.0 [skip ci]
- 295b28c chore(release): version v1.51.0 [skip ci]

### Miscellaneous
- a6cf061 trigger ci build
- 9e08b14 Fix subnet_ids
- 46f1192 Merge pull request [#116](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/116) from terraform-yacloud-modules/dependabot/github_actions/actions/cache-5.0.5
- c48cfdd return folder_id
- 339c343 return folder_id
- 390427f build(deps): bump actions/cache from 5.0.3 to 5.0.5

## v1.51.0 - 2026-05-27
### Chores
- 295b28c chore(release): version v1.51.0 [skip ci]

### Miscellaneous
- 9e08b14 Fix subnet_ids
- 46f1192 Merge pull request [#116](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/116) from terraform-yacloud-modules/dependabot/github_actions/actions/cache-5.0.5
- c48cfdd return folder_id
- 339c343 return folder_id
- 390427f build(deps): bump actions/cache from 5.0.3 to 5.0.5

## v1.51.0 - 2026-05-27
### Miscellaneous
- 46f1192 Merge pull request [#116](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/116) from terraform-yacloud-modules/dependabot/github_actions/actions/cache-5.0.5
- c48cfdd return folder_id
- 339c343 return folder_id
- 390427f build(deps): bump actions/cache from 5.0.3 to 5.0.5

## v1.50.0 - 2026-03-15
### Miscellaneous
- 8c6c3cc Add  require both deploy_policy fields, validate boot_disk_size ([#114](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/114))

## v1.49.0 - 2026-03-02
### Miscellaneous
- fbbcafa Merge pull request [#113](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/113) from terraform-yacloud-modules/dependabot/github_actions/hashicorp/setup-terraform-4
- 6d9b180 build(deps): bump hashicorp/setup-terraform from 3 to 4

## v1.48.0 - 2026-02-24
### Miscellaneous
- 4710a95 Merge pull request [#112](https://github.com/terraform-yacloud-modules/terraform-yandex-kubernetes/pull/112) from terraform-yacloud-modules/dependabot/github_actions/kvendingoldo/git-flow-action-2.16.0
- 0478e4c build(deps): bump kvendingoldo/git-flow-action from 2.2.0 to 2.16.0

## v1.47.0
## v1.46.0
## v1.45.0
## v1.44.0
## v1.43.0
## v1.42.0
## v1.41.0
## v1.40.0
## v1.39.0
## v1.38.0
## v1.37.0
## v1.36.0
## v1.35.0
## v1.34.0
## v1.33.0
## v1.32.0
## v1.31.0
## v1.30.0
## v1.29.0
