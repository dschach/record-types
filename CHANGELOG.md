# Changelog

## [1.8.1](https://github.com/dschach/record-types/compare/v1.8.0...v1.8.1) (2026-12-31)


### Chores

* **prettier-plugin-apex:** remove the duplicate direct dependency ([#311](https://github.com/dschach/record-types/issues/311)) ([6a40851](https://github.com/dschach/record-types/commit/6a408516f4701920083c70843f2c299b43dcfb2a))
* **renovate:** require dashboard approval for all updates ([#307](https://github.com/dschach/record-types/issues/307)) ([c267642](https://github.com/dschach/record-types/commit/c2676421a63a9d67261758b3c95847e847425d7b))


### Documentation

* **sfdox:** add a configuration file for Salesforce Documenter ([#309](https://github.com/dschach/record-types/issues/309)) ([77e0f6a](https://github.com/dschach/record-types/commit/77e0f6a91949da47211ae500b9ebc599e88805d3))

## [1.8.0](https://github.com/dschach/record-types/compare/v1.7.0...v1.8.0) (2026-11-26)

### Features

- **doc-assets:** start the sidebar groups open on the docs site ([6707f80](https://github.com/dschach/record-types/commit/6707f80dd87548101aea31e3dca39428670dae02))
- **scratch org:** enable Agentforce Vibes, lowercase RT in scratch orgs ([7b167be](https://github.com/dschach/record-types/commit/7b167be97c6bae2b89b40602eda08fdfe4e2a0ee))

### Bug Fixes

- **doc-assets:** make the ApexDox build portable and stop on errors ([#304](https://github.com/dschach/record-types/issues/304)) ([6707f80](https://github.com/dschach/record-types/commit/6707f80dd87548101aea31e3dca39428670dae02))
- **record-types:** use consistent casing for the default record type ([f76cf9b](https://github.com/dschach/record-types/commit/f76cf9bbf74820fa80c6982ae6c16498c71b30eb))

### Chores

- **api:** raise the source API version to match the metadata ([82b25bf](https://github.com/dschach/record-types/commit/82b25bf42a18b4db861d06c38b7ac566de0dce52))
- **api:** update the Salesforce API version ([#300](https://github.com/dschach/record-types/issues/300)) ([f76cf9b](https://github.com/dschach/record-types/commit/f76cf9bbf74820fa80c6982ae6c16498c71b30eb))
- **config:** migrate Renovate config ([#297](https://github.com/dschach/record-types/issues/297)) ([f5319cc](https://github.com/dschach/record-types/commit/f5319cca5e6703026ec711b0b53a2a7482c25b9d))
- **npm-scripts:** remove the unused local Apex server scripts ([6707f80](https://github.com/dschach/record-types/commit/6707f80dd87548101aea31e3dca39428670dae02))
- **pmd:** add allApexPMDCategories.xml ruleset ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))
- **pmd:** enable the relevant tests annotation rule ([0b05590](https://github.com/dschach/record-types/commit/0b055908b7c7d8bde0f9b14bcbd77de93a3edcce))
- **pmd:** replace apexQuickStart.xml with apexStandardRules.xml ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))
- **pmd:** update PMD rulesets and add Salesforce Code Analyzer ([#274](https://github.com/dschach/record-types/issues/274)) ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))
- **renovate:** Configure Renovate ([#263](https://github.com/dschach/record-types/issues/263)) ([ec57350](https://github.com/dschach/record-types/commit/ec573501702373493a3f3e35f6cb4f5b0923dc39))
- **renovate:** follow the shared x2od/.github Renovate preset ([#286](https://github.com/dschach/record-types/issues/286)) ([21ba8b3](https://github.com/dschach/record-types/commit/21ba8b3460585ac8e6b4299f1d4ac2a619cc6f69))
- **renovate:** use renovate.jsonc shared preset from x2od/.github ([6f1ffc4](https://github.com/dschach/record-types/commit/6f1ffc41393836053464b4a5110938853c4d3b3e))
- **scripts:** relax deploy checks and ignore permission set groups ([f76cf9b](https://github.com/dschach/record-types/commit/f76cf9bbf74820fa80c6982ae6c16498c71b30eb))
- **unpackaged:** remove quick actions from the Account layout ([f76cf9b](https://github.com/dschach/record-types/commit/f76cf9bbf74820fa80c6982ae6c16498c71b30eb))
- **vscode:** set the Apex PMD root directory to automatic ([0b05590](https://github.com/dschach/record-types/commit/0b055908b7c7d8bde0f9b14bcbd77de93a3edcce))

### Performance Improvements

- **RecordTypes:** add LIMIT 2000 to the RecordType query ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))

### Documentation

- **doc-assets:** document how to generate the ApexDox site ([8d32a2f](https://github.com/dschach/record-types/commit/8d32a2f7ff22f4895295d10804cbdbbe9f882b43))
- **readme:** add a changelog entry for Code Analyzer ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))
- **readme:** build the method tables as HTML and fix README details ([6707f80](https://github.com/dschach/record-types/commit/6707f80dd87548101aea31e3dca39428670dae02))
- **record-types:** update the class header copyright and author years ([82b25bf](https://github.com/dschach/record-types/commit/82b25bf42a18b4db861d06c38b7ac566de0dce52))
- **release please:** remove sentence case plugin ([4c5d0b3](https://github.com/dschach/record-types/commit/4c5d0b3d379e8d6a168c423d6756149ccde534fd))
- **site:** regenerate the documentation site ([6707f80](https://github.com/dschach/record-types/commit/6707f80dd87548101aea31e3dca39428670dae02))

### Tests

- **record-types:** add the relevant tests annotation to test classes ([82b25bf](https://github.com/dschach/record-types/commit/82b25bf42a18b4db861d06c38b7ac566de0dce52))
- **record-types:** improve test efficiency and cover the missed lines ([#302](https://github.com/dschach/record-types/issues/302)) ([82b25bf](https://github.com/dschach/record-types/commit/82b25bf42a18b4db861d06c38b7ac566de0dce52))
- **unpackaged:** format asserts and set the test class to without ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))

### Code Refactoring

- **record-types:** remove an unreachable null check ([82b25bf](https://github.com/dschach/record-types/commit/82b25bf42a18b4db861d06c38b7ac566de0dce52))

### Styles

- **doc-assets:** style the method tables on the home page ([6707f80](https://github.com/dschach/record-types/commit/6707f80dd87548101aea31e3dca39428670dae02))
- **format:** run shared prettier config ([#281](https://github.com/dschach/record-types/issues/281)) ([b880bf2](https://github.com/dschach/record-types/commit/b880bf2758daa8b356d71a11cdac82f659798c8a))
- **pmd:** group the Apex rules by use and sort them by name ([0b05590](https://github.com/dschach/record-types/commit/0b055908b7c7d8bde0f9b14bcbd77de93a3edcce))
- **prettier:** format files with the shared Prettier config ([c8ef849](https://github.com/dschach/record-types/commit/c8ef849b8d89f4b83f3d828672b39745d2633120))
- **prettier:** format Salesforce XML files with the xml parser ([f76cf9b](https://github.com/dschach/record-types/commit/f76cf9bbf74820fa80c6982ae6c16498c71b30eb))
- **prettier:** use x2od shared Prettier config ([#280](https://github.com/dschach/record-types/issues/280)) ([2e5f84f](https://github.com/dschach/record-types/commit/2e5f84f3483ee00ffedc6d033ba39ad75f36cb1d))
- **RecordTypes:** add PMD suppressions and fix the TestVisible case ([9ebf4ba](https://github.com/dschach/record-types/commit/9ebf4ba6aa4e4c6d7675b85edd850fe4060fbb58))

## [1.7.0](https://github.com/dschach/record-types/compare/v1.6.0...v1.7.0) (2024-07-29)

### Features

- Cleanup PMD violations ([#175](https://github.com/dschach/record-types/issues/175)) ([864a310](https://github.com/dschach/record-types/commit/864a310fe92575faa6fea75a9915014f8afd2c04))

### Chores

- Remove duplicate RT directory ([cdea740](https://github.com/dschach/record-types/commit/cdea7406de3f77f69c3cf56795934be17d3d2839))

### Documentation

- Include Snyk badge ([f9a2e99](https://github.com/dschach/record-types/commit/f9a2e99f26f2ddd9f29345cdb669f921c4fe7db7))

## [1.6.0](https://github.com/dschach/record-types/compare/v1.5.0...v1.6.0) (2024-03-09)

### Features

- Enable case-insensitive uses ([3eadfcf](https://github.com/dschach/record-types/commit/3eadfcf515650a6d25123da69f6629493b449692))

### Performance Improvements

- Efficient describe calls ([#141](https://github.com/dschach/record-types/issues/141)) ([3eadfcf](https://github.com/dschach/record-types/commit/3eadfcf515650a6d25123da69f6629493b449692))

### Documentation

- Fix RecordTypes class ApexDocs ([09ac8f5](https://github.com/dschach/record-types/commit/09ac8f50699ef247992cb6e5b603c67313073e13))
- Readme and description ([5a51375](https://github.com/dschach/record-types/commit/5a51375f1f93e543c229a127225fad67fa6e6f3d))
- **readme:** Update readme badges ([#140](https://github.com/dschach/record-types/issues/140)) ([7fad074](https://github.com/dschach/record-types/commit/7fad074933d414eea97fd48f628871949c9d56ec))
- Update ApexDox for v1.6 ([#142](https://github.com/dschach/record-types/issues/142)) ([5d799be](https://github.com/dschach/record-types/commit/5d799be167ae90d51a71ac5925f7c6af8105e8d0))

## [1.5.0](https://github.com/dschach/record-types/compare/record-types-v1.4.0...record-types-v1.5.0) (2024-02-15)

### Features

- Update SelectList methods - all and available ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))

### Chores

- Release package v1.5.0 ([#133](https://github.com/dschach/record-types/issues/133)) ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))
- Release package version 1.4.0 ([#81](https://github.com/dschach/record-types/issues/81)) ([46463a7](https://github.com/dschach/record-types/commit/46463a7489a31bde1405def49c655d4eea1c9035))
- Renumber to release 1.5.0 ([03f6794](https://github.com/dschach/record-types/commit/03f679466eec7873f435411d15fb38a01ceb1c6c))

### Documentation

- ApexDox css files cleanup ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))
- Include build section in changelogs ([a9faa41](https://github.com/dschach/record-types/commit/a9faa41758172188f7ef66a06b427e5cd5015369))
- **readme:** Fix deploy button images ([d3717fc](https://github.com/dschach/record-types/commit/d3717fc4f665a6e51f9f940d5fbe392db629f9c1))
- **readme:** Update method tables ([8b123c3](https://github.com/dschach/record-types/commit/8b123c33e4a818f4c630e7cc6beb7a7205781386))
- Update ApexDox ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))
- Update method tables ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))

### Tests

- Enhance testing for with/without record types ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))
- Include unpackaged SelectList test page ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))

### Styles

- **Prettier:** Update Prettier config file ([f9b9812](https://github.com/dschach/record-types/commit/f9b981272bb5e8e71698873f81bc02333ebcb950))
- **prettier:** Update prettier config to single quotes ([078fe29](https://github.com/dschach/record-types/commit/078fe29d5ac7972da8e63154d7e1a72c054b73e3))
- Run prettier on all files ([bbff33c](https://github.com/dschach/record-types/commit/bbff33cd07e1e35a44d4f6fdf668cb4c15160945))

## [1.4.0](https://github.com/dschach/record-types/compare/record-types-v1.3.0...record-types-v1.4.0) (2023-09-17)

### Features

- Overload get RT from Id ([#79](https://github.com/dschach/record-types/issues/79)) ([1344b75](https://github.com/dschach/record-types/commit/1344b7557093487751f9854840e15a0aa798fcb2))

### Documentation

- Update ApexDox ([f853dbc](https://github.com/dschach/record-types/commit/f853dbca5decf5674e5948d6084b3847fad5dbe1))
- Update ApexDox ([a3cded8](https://github.com/dschach/record-types/commit/a3cded8cb0e38a8ebc1e88853ac762a51522af52))

### Continuous Integration

- **deps:** Bump actions/checkout from 3 to 4 ([#71](https://github.com/dschach/record-types/issues/71)) ([2fb0b6d](https://github.com/dschach/record-types/commit/2fb0b6d7bc22fb5cea21a51fd82d86c7883dcc6e))

## [1.3.0](https://github.com/dschach/record-types/compare/record-types-v1.2.1...record-types-v1.3.0) (2023-08-19)

### Features

- Handle inactive RTs and RTs via PermSet ([#63](https://github.com/dschach/record-types/issues/63)) ([064e1aa](https://github.com/dschach/record-types/commit/064e1aaae4cd2cde7d9b086b5c6f36b5fa99897f))

### Bug Fixes

- Remove redundant methods, update docs ([#66](https://github.com/dschach/record-types/issues/66)) ([3487d30](https://github.com/dschach/record-types/commit/3487d30d100d3ae238d0bb8c88671845c1647993))

### Documentation

- **apexdox:** Update ApexDox, Changelog ([#65](https://github.com/dschach/record-types/issues/65)) ([ee2d5de](https://github.com/dschach/record-types/commit/ee2d5decbe6081b5ee2e25fa921fc8e3c2d78626))

## [1.2.1](https://github.com/dschach/record-types/compare/record-types-v1.2.0...record-types-v1.2.1) (2023-08-16)

### Build System

- **ApexDox:** Update ApexDox ([#62](https://github.com/dschach/record-types/issues/62)) ([ae8063b](https://github.com/dschach/record-types/commit/ae8063b090728a7f0530f9c46a97df0dfa5225cf))
- **deps-dev:** Bump @prettier/plugin-xml from 2.2.0 to 3.1.1 ([#56](https://github.com/dschach/record-types/issues/56)) ([d2f0a8a](https://github.com/dschach/record-types/commit/d2f0a8a4f225446e0f9a838281bfc4972ae8f5ac))
- **deps-dev:** Bump @prettier/plugin-xml from 3.1.1 to 3.2.0 ([#58](https://github.com/dschach/record-types/issues/58)) ([8ab6421](https://github.com/dschach/record-types/commit/8ab642103fac451268a643c34416531fe656a4af))
- **deps-dev:** Bump lint-staged from 13.2.0 to 13.2.1 ([#45](https://github.com/dschach/record-types/issues/45)) ([b8539fd](https://github.com/dschach/record-types/commit/b8539fdcc666ea4e5347952217b69d866179b360))
- **deps-dev:** Bump lint-staged from 13.2.1 to 13.2.2 ([#49](https://github.com/dschach/record-types/issues/49)) ([a058181](https://github.com/dschach/record-types/commit/a0581810b58034ad269efc70069b5ade03768c11))
- **deps-dev:** Bump lint-staged from 13.2.2 to 13.2.3 ([#52](https://github.com/dschach/record-types/issues/52)) ([f43ed99](https://github.com/dschach/record-types/commit/f43ed99571353fbc660c50b2b8316c825121c004))
- **deps-dev:** Bump lint-staged from 13.2.3 to 14.0.0 ([#59](https://github.com/dschach/record-types/issues/59)) ([3994458](https://github.com/dschach/record-types/commit/39944583e67d94ca7109348bbb8d273c623f0004))
- **deps-dev:** Bump prettier and prettier-plugin-apex ([#53](https://github.com/dschach/record-types/issues/53)) ([1c8fa7b](https://github.com/dschach/record-types/commit/1c8fa7b2b054b8d8ca04ca687c629604baa0ade3))
- **deps-dev:** Bump prettier from 2.8.4 to 2.8.5 ([#42](https://github.com/dschach/record-types/issues/42)) ([5e23e23](https://github.com/dschach/record-types/commit/5e23e23b61657ad84ece14b1167786c457a01ffc))
- **deps-dev:** Bump prettier from 2.8.5 to 2.8.6 ([#43](https://github.com/dschach/record-types/issues/43)) ([5995994](https://github.com/dschach/record-types/commit/5995994b4d3b4c66df5f045cdf41b58885936db4))
- **deps-dev:** Bump prettier from 2.8.6 to 2.8.7 ([#44](https://github.com/dschach/record-types/issues/44)) ([49e70d4](https://github.com/dschach/record-types/commit/49e70d47e2599217ec6bc8a3bdd0a61e0598923e))
- **deps-dev:** Bump prettier from 2.8.7 to 2.8.8 ([#46](https://github.com/dschach/record-types/issues/46)) ([4511236](https://github.com/dschach/record-types/commit/45112367d01159858060a557fcee29afc94ef709))
- **deps-dev:** Bump prettier from 3.0.0 to 3.0.1 ([#57](https://github.com/dschach/record-types/issues/57)) ([773c11c](https://github.com/dschach/record-types/commit/773c11cca3bcfb4e42904a7f23b643d30aa8efb8))
- **deps-dev:** Bump prettier from 3.0.1 to 3.0.2 ([#60](https://github.com/dschach/record-types/issues/60)) ([93c293e](https://github.com/dschach/record-types/commit/93c293e30c5d6f38de85ad25d744a24713f47700))
- **deps-dev:** Bump prettier-plugin-apex from 1.12.0 to 1.13.0 ([#47](https://github.com/dschach/record-types/issues/47)) ([0bbb6b5](https://github.com/dschach/record-types/commit/0bbb6b5b46c2f7d0eddd1a486cfb37b33b43d062))
- **deps:** Bump yaml from 2.2.1 to 2.2.2 ([#48](https://github.com/dschach/record-types/issues/48)) ([3bfb579](https://github.com/dschach/record-types/commit/3bfb5796375a49334b58d28a0d88a5d1c28b0946))
- **sfdx:** Update sfdx cli to sf cli ([#61](https://github.com/dschach/record-types/issues/61)) ([eb80d9e](https://github.com/dschach/record-types/commit/eb80d9e7902dc3665b0fb931c27ff5a45050ffdf))

### Documentation

- **ApexDox:** Update highlight.js library ([b8f7630](https://github.com/dschach/record-types/commit/b8f7630f62c08495733fee3e887e70f02dd94482))

### Bug Fixes

- **build:** Fix pull request GitHub action ([9f55805](https://github.com/dschach/record-types/commit/9f55805ecf11a97bacb5dc23f07541f7c8971dd2))

### Chores

- **linguist:** Exclude vendor js files ([#50](https://github.com/dschach/record-types/issues/50)) ([9d7bcfa](https://github.com/dschach/record-types/commit/9d7bcfae729329075f116614561a9c805a19211a))

## [1.2.0](https://github.com/dschach/record-types/compare/record-types-v1.1.0...record-types-v1.2.0) (2023-03-14)

### Features

- Implement release-please ([#40](https://github.com/dschach/record-types/issues/40)) ([d254692](https://github.com/dschach/record-types/commit/d254692598fe7ed523fa25801d1037916677ed85))

### Bug Fixes

- Bump @sideway/formula from 3.0.0 to 3.0.1 ([5bca1b8](https://github.com/dschach/record-types/commit/5bca1b8af368115bdea5e28563930edbe716fa39))
- Bump lint-staged from 13.1.1 to 13.1.2 ([2ef66b1](https://github.com/dschach/record-types/commit/2ef66b110fb7ef976a943079404256cad22cdadd))
- Bump npm from 9.4.2 to 9.5.0 ([174b6c7](https://github.com/dschach/record-types/commit/174b6c74a49b88648b06fdf7f0c6bfc423aece9b))
- PR testing only on force-app path ([1395d3a](https://github.com/dschach/record-types/commit/1395d3a14e9c51f3a25fd1fe23ee7f225e78d094))

### Continuous Integration

- **dependabot:** No scratch org on dependabot ([#38](https://github.com/dschach/record-types/issues/38)) ([c8d21dc](https://github.com/dschach/record-types/commit/c8d21dc1c869b2f5fae989ff5de7629f902dc993))
- **dependabot:** Scope dependabot PRs ([dc02bba](https://github.com/dschach/record-types/commit/dc02bba2c461e1697fcff3463163075d450b3428))

### Build System

- Bump lint-staged from 13.1.2 to 13.2.0 ([#37](https://github.com/dschach/record-types/issues/37)) ([f981c20](https://github.com/dschach/record-types/commit/f981c208363d67a246a44fa795e6a0e1e3d93774))
- Bump prettier from 2.8.3 to 2.8.4 ([d01b32f](https://github.com/dschach/record-types/commit/d01b32f1484cac2f42b8f21acf3225c360939117))
- **npm:** Bump npm from 9.4.2 to 9.5.0 ([#36](https://github.com/dschach/record-types/issues/36)) ([54c0f2a](https://github.com/dschach/record-types/commit/54c0f2ad3bfd8c9e2d6dcc2dbcec64a575bf0b71))
- **npm:** Remove npm dev-dependency ([aea80de](https://github.com/dschach/record-types/commit/aea80de8cfbe9be680e72f14f41c01a1bd3cd3d8))

## [1.1.0](https://github.com/dschach/record-types/compare/recordtypes-utility-v1.1.0...recordtypes-utility-v1.1.0) (2023-02-08)

### Features

- API 56, new methods ([#27](https://github.com/dschach/record-types/issues/27)) ([cb53adc](https://github.com/dschach/record-types/commit/cb53adcd31611235122038eb5f11622daf12b6ca))

### Bug Fixes

- Bump lint-staged from 13.1.0 to 13.1.1 ([#25](https://github.com/dschach/record-types/issues/25)) ([ce97526](https://github.com/dschach/record-types/commit/ce9752620d25761c54984c68cfc7ae62af51314b))
- Bump npm from 9.4.1 to 9.4.2 ([#26](https://github.com/dschach/record-types/issues/26)) ([1aa9923](https://github.com/dschach/record-types/commit/1aa9923e5d3a1f3d6b53be5befc4663e13640474))
- Change Active to Available ([8973e2b](https://github.com/dschach/record-types/commit/8973e2bcd544ec37200331a3c68df5984774d660))
- Change Active to Available ([76e1d0b](https://github.com/dschach/record-types/commit/76e1d0b7c7979474dddfc93f5a819d12218808dc))
- Highlight 11.7 ([632b1fe](https://github.com/dschach/record-types/commit/632b1fe94c71ff100ff347bd5b7133eeb7676fe2))
- Highlight 11.7 typo ([8973e2b](https://github.com/dschach/record-types/commit/8973e2bcd544ec37200331a3c68df5984774d660))

### Miscellaneous Chores

- Release 1.1.0 ([3be676c](https://github.com/dschach/record-types/commit/3be676cec236890318a7dd66e137f8c5fb1da8a3))

## [1.1.0](https://github.com/dschach/record-types/compare/record-types-v1.1.0...record-types-v1.1.0) (2023-02-07)

### Features

- API 56, new methods ([#27](https://github.com/dschach/record-types/issues/27)) ([cb53adc](https://github.com/dschach/record-types/commit/cb53adcd31611235122038eb5f11622daf12b6ca))

### Bug Fixes

- bump lint-staged from 13.1.0 to 13.1.1 ([#25](https://github.com/dschach/record-types/issues/25)) ([ce97526](https://github.com/dschach/record-types/commit/ce9752620d25761c54984c68cfc7ae62af51314b))
- bump npm from 9.4.1 to 9.4.2 ([#26](https://github.com/dschach/record-types/issues/26)) ([1aa9923](https://github.com/dschach/record-types/commit/1aa9923e5d3a1f3d6b53be5befc4663e13640474))

### Miscellaneous Chores

- release 1.1.0 ([3be676c](https://github.com/dschach/record-types/commit/3be676cec236890318a7dd66e137f8c5fb1da8a3))
