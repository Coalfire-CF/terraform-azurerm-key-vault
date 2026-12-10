# Changelog

## [3.0.1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v3.0.0...v3.0.1) (2026-12-08)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#183](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/183)) ([727f8e2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/727f8e2d339f42ac09438ffbfe970079df41c338))
* **deps:** bump the org-actions group with 7 updates ([#184](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/184)) ([223ecb9](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/223ecb91e7e3a064e657969be0165273b43f73b7))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/375)) ([#179](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/179)) ([f2b6274](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f2b6274dd078424456e3c5d703e53df5bd955174))

## [3.0.0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v2.0.1...v3.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* public access off, premium SKU, RSA-HSM keys and 90-day soft delete by default. network_acls is not nullable and defaults to deny. kv_name needs 3 or more characters.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#177](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/177)) ([e0e737e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e0e737e742113acd6dc1e4214988a7775b441d50))

## [2.0.1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v2.0.0...v2.0.1) (2026-10-20)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#173](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/173)) ([872f856](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/872f856d55164a844fd59b2232316fee16253f82))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.2.4...v2.0.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* require Terraform 1.16 and azurerm 5.7 ([#174](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/174))

### Features

* require Terraform 1.16 and azurerm 5.7 ([#174](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/174)) ([6ec42ba](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6ec42ba501cb02cffe9da47a1a9587ff069fccf1))

## [1.2.4](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.2.3...v1.2.4) (2026-10-20)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 6 updates ([#166](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/166)) ([c37bdc7](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c37bdc7bc2b39f090ae6e06138ae2460cb2f44d5))
* **deps:** bump the org-actions group with 7 updates ([#172](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/172)) ([ea2936e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ea2936e4ca2c43c03b118000b4b45dc2ce8a9fcf))
* **docs:** generate README from _header.md and _footer.md ([#164](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/164)) ([1aaea5e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/1aaea5e8d5d937d742feaab215d791c2c2601e96))
* refresh PR template ([#161](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/161)) ([4f6c2a0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4f6c2a0c5a4c93beb52e48a1f1f887daec675da2))

## [1.2.3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.2.2...v1.2.3) (2026-08-05)


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([70d1565](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/70d1565e29c93192e370d6172339dbe450fbd9d7))
* **dependabot:** pilot group-by fan-out collapse (Actions[#282](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/282)) ([#157](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/157)) ([e1bbbd5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e1bbbd5201c5c9d4ef737eaaaefdd4db725819ff))
* **deps:** bump the org-actions group with 7 updates ([#156](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/156)) ([ca49093](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ca490938c2daaf507f7ae4b374bb8f852ee4118b))
* **deps:** bump the org-actions group with 8 updates ([#145](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/145)) ([0e8e8ac](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0e8e8acb1f271ab6f7955b840b6acef4d4575965))
* **deps:** bump the org-actions group with 8 updates ([#147](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/147)) ([96343c4](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/96343c4a72017d1d5f7c73cde6f11a64f56dcbd3))
* **deps:** bump the org-actions group with 8 updates ([#148](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/148)) ([f4157f5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f4157f57123342b28cd19465f9ab893e57796139))
* **deps:** bump the org-actions group with 8 updates ([#149](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/149)) ([10c436f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/10c436f9365758cd5bf4e99f2331d2e79429b6df))
* retire org-tree-readme ([#150](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/150)) ([c9d8825](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c9d88259845605e63fbb316cdb70559e77bf5a4e))

## [1.2.2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.2.1...v1.2.2) (2026-07-07)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide — ADR-0017, Actions[#130](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/130)) ([#130](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/130)) ([53f3137](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/53f3137eac237c1e8223a9a25aaef7a0541f2448))


### Miscellaneous

* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#144](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/144)) ([ce11ab2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ce11ab240852a5f9840182fa916f8211eb9e88b4))
* **ci:** re-pin org workflows to Actions v0.8.1 + dependabot auto-merge ([#132](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/132)) ([a357521](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a357521e1adbe256765a3f751d63c4cf4adc2980))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([f25c371](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f25c371e99e53187d93853a5b9347c4cfbaa994d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.5.1 to 0.6.0 ([eb19855](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/eb19855bceda407e71c0314dc5da245e815184a2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#136](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/136)) ([7e62043](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/7e620436d5e947b50f122d29e157f4b95f66a41a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#140](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/140)) ([0b62a46](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0b62a469acd2630f8365dd642ce768923a48394f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#134](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/134)) ([573d09f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/573d09f3ca453825f92fb1aab287d3999b1ef835))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.8.2 to 0.10.0 ([#142](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/142)) ([d7e4fdf](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d7e4fdf77e21700501bcf9225613ec72a2d51a0c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([6c7e3c9](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6c7e3c93462c35fe2b87581cc5f926dc6f925655))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.5.1 to 0.6.0 ([9206832](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/92068325fe170b08a0a868376e1623846d6ea507))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([dcc9fde](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/dcc9fde0ca96b4fa0de984cd3f6be9f8b22ffb4c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#133](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/133)) ([69ed084](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/69ed0847e5c56a19ab5e3bb1f3357a26878224d0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.5.1 to 0.6.0 ([4a2e1d5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4a2e1d5bf24c31caccba9301a946695ad4a3f9ae))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([e845d2a](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e845d2ae669e3f63458334037e82a11ad2f8e631))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.5.1 to 0.6.0 ([1659583](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/165958334dac7aaf39d31cacb3a167bf0bbb5568))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([235d145](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/235d145a462c68ba32c13dfd336fe7cb7b2eee53))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#137](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/137)) ([6da098b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6da098b9ad05e6b1e553292c19c7f5dcc4a1a7a3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.5.1 to 0.6.0 ([32f60d0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/32f60d0a80b2aad0069c57ee1f43f75e12a2ab27))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.8.1 to 0.8.2 ([#135](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/135)) ([25a1313](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/25a13132ed5e20e244a2e5d407675901ebc220f6))
* **deps:** bump the org-actions group with 6 updates ([#143](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/143)) ([2e0dfa0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/2e0dfa06f150c204c82b8196fef1a5a362e584d7))
* update README tree ([686e1bf](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/686e1bfa0839331cd179631b309ac1ab86c52400))
* update README tree ([eae6856](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/eae6856d5e73e63a58d215e0b261715ed05b86c4))
* update README tree ([4166220](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/41662207e0879cda0d52564a1dafbcb1c04f1add))
* update README tree ([ee7865c](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ee7865cd54ad3225359c2de214fc4c4cccc4e837))
* update README tree ([5bc864f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/5bc864f94e27646502298947ba8d7d14904306cf))

## [1.2.1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.2.0...v1.2.1) (2026-04-29)


### Bug Fixes

* tf validate workflow ([2009c07](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/2009c077e27cba49f778e8faef7fd610e3e4d217))
* tf validate workflow ([686e349](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/686e3491f3d0ec822e2f1321dc70427d09fe5a75))
* update license year to 2026 ([#43](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/43)) ([d1ae17b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d1ae17b5868cffa9a1bf3648e9fc3492b85e4664))
* use correct CoalForge team slug ([6e30c96](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6e30c96c4126c7af3940194909eda83d8c4098bf))


### Miscellaneous

* **deps:** bump actions/create-github-app-token from 2 to 3 ([f345355](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f345355654fb30b20fb0162dea0d21b3f9e56562))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([2209a3a](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/2209a3a68b384e3f25a8edc09228e2bbc09cf40b))
* **deps:** bump actions/github-script from 8 to 9 ([40d3864](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/40d38648bee08b8b99a0806405e134e545ea3e98))
* **deps:** bump actions/github-script from 8 to 9 ([e76e979](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e76e979fe9cb0bbaab4e499d54e460b4c5837069))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([0ac4ea3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0ac4ea3d5c7aba8f118ced349d35e20de8a5bc22))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([5996ca5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/5996ca5f5ca4d5e0f585befe48279a1df3cef2fb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([4ae5f2f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4ae5f2fc7c3cb7cddcf1308790a272fd1426e121))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([2d18435](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/2d184351401436f68af33c7d08a1ae0aa37b71cd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([81b9d4f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/81b9d4f42d8b1772c2cc9e767d4e2c4eca0cc0de))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([83b5a52](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/83b5a528931a2c601f2330e7011da57adbd0b170))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([97e47e8](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/97e47e8a401d515d54889baccf2d80a66cd91f1d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([ba7455b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ba7455b6044b4dbc16d358b280be85d49e840f20))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.0 to 0.2.1 ([99e1fcc](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/99e1fcc9e00b8bc5eb24ba5f24dde4a18f762d22))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.1 to 0.2.2 ([a917f1a](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a917f1ae7a9b72092b6e150f0c7bbcfa86f8bd92))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.2 to 0.2.4 ([34dd412](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/34dd412dc38bfcba63114c3655ff65a0a9d33cd3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.4 to 0.3.0 ([28b3434](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/28b34344a77893612d0fc1d3738db9519de2b7ca))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.0 to 0.3.1 ([1d6dbbf](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/1d6dbbf317c3b4403659d2564a21410e7ae658b4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.1 to 0.3.2 ([e3ab523](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e3ab52354d5c13066b08d70b60bfdb95f941e89f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.2 to 0.4.1 ([32d3594](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/32d359481e4397c9e57f7d77d28e586148569a5f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.1 to 0.5.1 ([3f4ba1b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/3f4ba1b46b69e18e27cdd6481ece8b9f14eed3ae))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([d1d991d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d1d991d5e4489e6ff57dd725fc4df683ae854685))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([203f4fc](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/203f4fc37a77ee28afed421543edd83f9ac49a39))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([e6edbcc](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e6edbccc978ea8a35b9282aa4a63fd79dd688ed3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([ad38c72](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ad38c72af34dfba27a7b060a0659e4ce9d97c102))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([1f7124f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/1f7124fadc076e5d832a85bf8ffd38dfcfe043bd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([92ee5cc](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/92ee5cc0fa14cb19dbd8f768efa4f18d7c962d8e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([3401188](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/34011887794834c18fbceac25384c65a229bf853))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([e8f27f3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e8f27f38fdeb337d57c8800f7c256e0aea9df492))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([efe0e3f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/efe0e3f7b7bdf559f6f340d5965fe49213aa8d35))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.0 to 0.1.1 ([ee384d9](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ee384d9f8689c5c477e9609f707901b5f8bd4550))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.1.1 to 0.2.1 ([657803c](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/657803c9875bde1fdc9efa2bf3dd7b7d9dfda9e7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.1 to 0.2.4 ([574c384](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/574c3843411c2bea8f0838bbde50d118c87f3f57))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.4 to 0.3.0 ([93b4674](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/93b467478376df7bd5a76967201305b3eff99f59))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.0 to 0.3.1 ([c03ba52](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c03ba52e35136ba842d192e46a8617c433bb1a96))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.1 to 0.3.2 ([78b0c9b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/78b0c9ba625e2d9ef19b69a7b688c54ad9f704db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.2 to 0.4.0 ([7dd333f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/7dd333fa34e00132ea29cfb84fd3a392bc65f656))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.0 to 0.4.1 ([4eb7f66](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4eb7f667bc4b26366394e03edd25d6318ac2efd0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.1 to 0.5.1 ([edb0936](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/edb09368dbe07520d13eda99fd0710ef466ea641))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([7783239](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/7783239e4e6cd19ac10f6d3af22970d2cc00aff3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([fe46ae6](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/fe46ae66f97ce1ff225862e88739e6674241b5ba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([df2f476](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/df2f476815d3a8577945fcb3e6b46a0862174c0f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([539be5e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/539be5e5299a6a8e6c78db0c0be049d82dcacac5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([1cfa9f0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/1cfa9f0f4218ec234d7c2aaf19e86fa263af3e21))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([432984d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/432984d3e6933f0c06a8a87a910070cdc5586d87))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([62ad741](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/62ad74176fad0194fa3c79baa8187eaa93dc9e45))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([92e2dbe](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/92e2dbe9ba6daef73548a947ce35401538dd4b4d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#49](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/49)) ([ec45d61](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ec45d61ebb8419cd864fe5f755acfc1af09fd23b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.1 to 0.2.1 ([20fd60c](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/20fd60c2ee7f2e61bcb36c71603e7a15e3b6d6b9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.1 to 0.2.4 ([0e18149](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0e1814952cf00f2a54799754b44e26c9a1970b4a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.4 to 0.3.0 ([ed4a129](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ed4a129a1eb7d4220f1dcefb36cc649eedd60e61))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.0 to 0.3.1 ([88dcfff](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/88dcfff9044af076092acea9bd306b242ef8609b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.1 to 0.3.2 ([7f4b1cb](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/7f4b1cb03df334b9aee3facbf8f6a7d93805ea1e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.2 to 0.4.0 ([11e4b37](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/11e4b373e5d85a2022b1bcde18d0ae81ae0cf11a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.0 to 0.4.1 ([78b67b3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/78b67b355eb0305b536addfce799a26487cd9a3c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.1 to 0.5.1 ([27acad8](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/27acad87321a2f1a2d94c5319d4b474815edcc92))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([149edb2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/149edb291903215bf5259a7a946c1b8129de3abe))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([d4e09af](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d4e09afdd91fda7375164815da901260ec723328))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([bb30c23](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/bb30c234907ed2c8a7e0b055c261c2145fe99a09))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([1ac240f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/1ac240fb4aa65914354b2725e9a10c8f4c633627))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([88efd6a](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/88efd6aa957cb9ee6c6a2f75dd94935e0bd44d13))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([06ddefd](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/06ddefd16ae59166d036b0105b25b2e5c61cfc6c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([442ecaa](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/442ecaa4ebe8c3f76c1545bb73119f9c766e8540))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([bc7ada6](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/bc7ada6579cc27a86d1b8fdf1b3401aca4e3542e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([610cee9](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/610cee978a2121166df474e0d916bb7fa35370e5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.1.0 to 0.1.1 ([0c85bd0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0c85bd07d2b600a0eceb99da90cb8a0b6eb9d4f3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.2 ([d14cafb](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d14cafb276d3c7f17eaf647cd7ba90e087d42617))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.2 to 0.2.4 ([efd8594](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/efd8594194be3f3cb2fb713659e92a0b6929520f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.0 ([f48d0fc](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f48d0fc9c67843a77a2042f09f681a7a4f3cb253))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.0 to 0.3.1 ([6e2e1b3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6e2e1b34f05f3108435854fbacc1c0d1f8cf6fcd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([d80f356](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d80f3563b72d4aff8f522a2c26abfd58a6cdbb25))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.0 ([b8a00a5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/b8a00a517382d40c5dffb9365422d8ba41924e92))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.0 to 0.4.1 ([a564217](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a564217cd6834a095d07973feaabc0e7cce0ae49))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([3fcbcfa](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/3fcbcfa070a0c16687a6ee8afacc4df5756129f6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([c69ed3f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c69ed3fe5a53a755f0f2930ade0e8d3c7b9dc11e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([c2466d6](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c2466d62497efe397c933c57d3631cacc8877277))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([8981562](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/898156222d5db6c0dbee50854c7b731b98a52dc7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([703958c](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/703958c38c4cd7a2d0fd9eaa43d86fd88beaef98))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([7a23bce](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/7a23bceb777b7d66d646acecc78cc88a1142ca34))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([a4ebd2f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a4ebd2fb7e06e21f7c745e829a9be1c96a397afa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([5832e6e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/5832e6e3faacd23542122d794b9dc654984daeea))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#48](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/48)) ([aa586ba](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/aa586baaa45036bffc851789027b261ac954c87d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.1 to 0.2.1 ([a57edf4](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a57edf44764a50a2e4b9408d1d0d2084ef5ff1cf))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.1 to 0.2.4 ([f8b6426](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f8b6426bc2f5adc2052b217abab7fa9155795dc2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.4 to 0.3.0 ([6468bf0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6468bf021bb7c38e35709f031ce912a8935c6309))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.0 to 0.3.1 ([dc51e8d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/dc51e8d5e09ca7b69e63aaa70172a4d8dd9b5e19))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.1 to 0.3.2 ([dc99752](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/dc997522defbc09a56f78ede15c56dc57b416deb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.2 to 0.4.1 ([4a5eae3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4a5eae3c1b865e8955bf66aefad502329f9872dd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.1 to 0.5.1 ([05eb2cb](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/05eb2cbe8de74e2f638828a455dc6854f105b9c7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([ff83aa4](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ff83aa40f7b8f0700aeae7d2a34a2d601d02c4b8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([cd3aa40](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/cd3aa40a3d892c65511a716442f5a62b0eaabe0e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([d6e5283](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d6e528312467b8ed0176ccbbf4d70c3b04782821))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([3fdfdf0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/3fdfdf0179c9c830958b16c82443c8c90ee8fb32))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([b28ad08](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/b28ad08c8e0c4b2b5172444897c4cb676a40c098))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([35241dc](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/35241dcb76ec987bafa936220c8cce75d277c88a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([6c86d48](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6c86d484c6abcaa8d7d3fb5a2c0d0d6b9b91d2d5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([087990f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/087990f725031271c0666d9fcad2ac59712a5842))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.0 to 0.1.1 ([128fa27](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/128fa2711c495ff6970091192039568b953146f5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.1 to 0.2.1 ([a15896f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a15896ff5791fa15483199503dc0a6efedfcd325))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.1 to 0.2.4 ([ca79677](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ca796772da2db272dd1d6f980ffca0c56d05da83))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.4 to 0.3.1 ([663b39e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/663b39e31f6e006ae7afbcd8685869cdc83973cb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([fc13c2f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/fc13c2f93094db0092049cb455c6ae9dcee7f001))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.0 ([2324a3e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/2324a3e4a9d9151b8c38549ebc126a5cf1c672a4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.0 to 0.4.1 ([552f8c1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/552f8c132d3305fc3352c2fb19de49754c9910a8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([4757fbf](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4757fbfc975fb7f7bfb873477d66461677c80115))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([0544f67](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0544f67a62f002153c112144b5f471f339e3f322))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([df961c4](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/df961c4ac421e8c9d40557bebd91fec5a1cee8ae))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([d5f0ff6](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d5f0ff6215e1d57640ee27ef4cec98c18b8444f2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([34296f2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/34296f2e44439f6564f6095fbbb67247417a7264))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([715a111](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/715a1110f9942bc305b328bdd9a69c51dd3ab131))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([aaf5752](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/aaf5752defe3a44b21ee36ae6db147548ea0e77b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([e4e1450](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e4e145062a11c33e96d4710a65b8dde7e01e8358))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.0 to 0.1.1 ([44307e1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/44307e1552137094e5997509db49e3f8f798885f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.1 to 0.2.1 ([8f551cd](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/8f551cd3fdc2da5b6051b8b019bef04b51e80756))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([a892f21](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a892f21ee65372fbbfd49b2fe55f8bb8f2efc01e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.1 ([a238763](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a2387637e1992b66c245ad2c48d2ddbefa29101e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([55de4e2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/55de4e2ce7413068b0566fac68c32b07a60c0750))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.1 ([5ad00d1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/5ad00d164d2aa1890377a3e19fd69342057044be))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([de76cb0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/de76cb0e28ccef8f2852ab4ecf939bc97dd3b23d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([23ebc4e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/23ebc4ee91b1409966f43289b1af73b92ec0dc87))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([b34c530](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/b34c5303e66f26c82efb81bae95784acd3906e7e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([e9a7b7f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e9a7b7f7c042b686a2344523fa64c69d50f81315))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([c2c9c4b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c2c9c4b0386d894d355c8cb1de01a324e8c35f4c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([c66ad42](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c66ad42c891e33ed24b331ae34287db6c1071b19))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([cf29d08](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/cf29d088f9bb8cb3e0da95e998774e34d08e5850))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([50b4c9b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/50b4c9b3a404cc4403611f8e0befa85daa769232))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([87ac845](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/87ac845cfeaa9dbce1803cae640a26fb92adef01))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.0 to 0.1.1 ([e019fc2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e019fc27ac4675a2b668d9832b4d050565e5be8a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.1 to 0.2.1 ([51f1f82](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/51f1f82e22ecc6bb5bc8a64d6fa4d55864524c33))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.1 to 0.2.4 ([bd8399e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/bd8399e6ed08fa6431429742735a0d378fabc5a5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.4 to 0.3.1 ([d927803](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d927803e6d0779b72bc303be8487b18bb4423008))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.1 to 0.3.2 ([6c99f73](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6c99f73746cf9583ac87cc114a26c9805595564e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.2 to 0.4.0 ([816844e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/816844ed9df8df79ec18fe001d7e381909790c1f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.0 to 0.4.1 ([813628e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/813628e8f3297a09daf7307321ed9fece79d3e78))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.1 to 0.5.1 ([8fb9a9d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/8fb9a9dcb58ed9315c55c5026906e5f8a581ceaf))
* **deps:** bump diag::terraform-azurerm-diagnostics ([be82f50](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/be82f50dd4d9da9e969ebbf790a3ff527519aa35))
* **deps:** bump diag::terraform-azurerm-diagnostics from 1.1.4 to 1.1.5 ([1685a4b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/1685a4b56f98219dd5f6bd4efc297434eb367a09))
* mass update push by coalforge ([776c3bd](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/776c3bd8651c00eb5098e265d62ee842e1cfa684))
* update CODEOWNERS ([a9128ad](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a9128ad0b87441a33ef782a0333b2ffdf8b479d4))
* update CODEOWNERS ([f2dfaf2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f2dfaf22dae587c8a179f43b7e7f9ca36959ac54))
* update org-release.yml to v0.2.1 ([#50](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/issues/50)) ([e01c479](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/e01c4796e434add2b545dd5811a59ee08b2a9da5))
* update PR template ([0e1162d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/0e1162d624d5c70ca070f5a24bd9e6c9bf0fdbf2))

## [1.2.0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.1.4...v1.2.0) (2025-12-30)


### Features

* Key Vault optional access policy set ([a85aeb3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/a85aeb3fa63e6bcffb7c59e1837b4201137e2282))

## [1.1.4](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.1.3...v1.1.4) (2025-11-19)


### Miscellaneous

* remove obsolete update-readme-tree.sh script ([168dc9a](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/168dc9a34711654ffcd0de5837fa122f45952609))
* remove obsolete update-readme-tree.sh script ([4454896](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/44548969257e18f7d23cef9e93eaba5af4e3b5d2))
* remove old LICENSE file ([b7de65b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/b7de65b02efd31cbf5bdbb1f29e0d735c029dee6))
* remove old LICENSE file ([cab470b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/cab470be780a7b5540373f1a4801b7e95e58424f))
* update README tree ([f13d92e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/f13d92ef44c22e85642f55628808acaf466f1dd8))
* update README tree ([6c5460c](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/6c5460c1622e2faade9a3e9e006fa6cd78d2e843))

## [1.1.3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.1.2...v1.1.3) (2025-11-11)


### Bug Fixes

* var defaults ([3cb9202](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/3cb9202979b96054cf1e1b7513405ef03f1015b9))


### Miscellaneous

* **deps:** bump diag::terraform-azurerm-diagnostics from 1.1.0 to 1.1.4 ([295fa1f](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/295fa1fada896d0cc0400b3856bc521f39d95abb))
* update README tree ([43b2df5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/43b2df50cfc8e4d6e360e818f096f7a4cfabce89))

## [1.1.2](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.1.1...v1.1.2) (2025-10-16)


### Miscellaneous

* **deps:** bump diag::terraform-azurerm-diagnostics ([5503c8b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/5503c8bf306ed8a18661c443bef5b890e6dfcd09))
* **deps:** bump diag::terraform-azurerm-diagnostics from 1.0.6 to 1.1.0 ([8ab33f9](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/8ab33f9552213a96fed0021bd6381a66396ed7d3))

## [1.1.1](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.1.0...v1.1.1) (2025-10-15)


### Bug Fixes

* ouput fixed ([9771eab](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/9771eab004c031a46752cb073eb154a94d347f58))


### Miscellaneous

* update README tree ([55195b8](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/55195b89c32ad41c0d64c8f18a2cbcfead2ed1b0))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/compare/v1.0.2...v1.1.0) (2025-10-14)


### Features

* added kv_certificates submodule ([fa13d75](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/fa13d7573f060c0dcb4e40da67eaf876ccbbdb3d))
* initialize dependabot (coalforge) ([297039a](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/297039ade769a9b0f4528638187ed45e76645823))
* initialize dependabot (coalforge) ([4342434](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4342434b370b9477fe056db22f7b569b26c1f78e))
* initialize release-please (coalforge) ([52f5ac3](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/52f5ac373f4e7fcf3989de9cdfc2876b286e86c4))
* initialize release-please (coalforge) ([4f2b38d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/4f2b38d78b805cb3dbd76921ebbad0180f6eca89))
* kv key submod ([b10e961](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/b10e961b1fe2d71336768567e207ba1957a80fb6))
* remove gitignore, upgrade azurerm version from =&gt;3.74 to ~&gt;4.0, improve azure auth ([d84b6f5](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/d84b6f54406d62183c57b7d32d42ff43b9e9bdce))
* solve false drift alert due to normalization ([8c1153d](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/8c1153d1dba5a4e2b6e74e21f4a53c7ce4c07bc9))


### Bug Fixes

* kv variable defaults ([dff816b](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/dff816bf123b22d2a06af8138da1741e16f76ab1))
* mod syntax + codeowners ([ce3bbae](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/ce3bbae4b53d8d1d36404e8e8d46ebcac7f71ae4))


### Miscellaneous

* refresh dependabot.yml & TF sources ([c4c149c](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c4c149c12e5b5aa11631ccd893f60913b0987f7e))
* refresh dependabot.yml & TF sources ([9bca51e](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/9bca51ea18fdfb5128aeeb1a15752bf489dbe38c))
* Sync template files ([aa5baf6](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/aa5baf62bad1df38c561d0e75bca13341a6c3fe4))
* Sync template files from Coalfire-CF/CS-ToolingTemplate ([c36ccd6](https://github.com/Coalfire-CF/terraform-azurerm-key-vault/commit/c36ccd64a7999f79a034865c0cc355f49dd9dc3f))
