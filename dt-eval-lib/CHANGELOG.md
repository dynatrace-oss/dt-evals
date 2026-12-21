# Changelog

## [0.0.25-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.24-alpha...dt-eval-lib-v0.0.25-alpha) (2026-12-21)


### 🐛 Bug Fixes

* bump ws to 8.23.1 to resolve GHSA-37g9-w4hg-h9qr ([#267](https://github.com/dynatrace-oss/dt-evals/issues/267)) ([c703672](https://github.com/dynatrace-oss/dt-evals/commit/c7036727b65ae7b82510f4c85b3eb0c0fa9ad26b))
* update audited protobufjs lockfiles ([#269](https://github.com/dynatrace-oss/dt-evals/issues/269)) ([054f7d4](https://github.com/dynatrace-oss/dt-evals/commit/054f7d4858868e534997a68a3bb5279447ef3509))


### 🧹 Chore

* refresh npm audit lockfiles ([#270](https://github.com/dynatrace-oss/dt-evals/issues/270)) ([5e11eff](https://github.com/dynatrace-oss/dt-evals/commit/5e11eff4f7b0a76caa8409172f5382bf0c8dcfaf))

## [0.0.24-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.23-alpha...dt-eval-lib-v0.0.24-alpha) (2026-11-16)


### 🐛 Bug Fixes

* bump @aws-sdk/xml-builder to drop vulnerable fast-xml-parser ([#265](https://github.com/dynatrace-oss/dt-evals/issues/265)) ([47366e1](https://github.com/dynatrace-oss/dt-evals/commit/47366e18ab922173ff419f925132bcf70161c229))

## [0.0.23-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.22-alpha...dt-eval-lib-v0.0.23-alpha) (2026-11-10)


### 🐛 Bug Fixes

* **dt-eval-lib:** send only the API key to Vertex AI ([#261](https://github.com/dynatrace-oss/dt-evals/issues/261)) ([917d25f](https://github.com/dynatrace-oss/dt-evals/commit/917d25f1624ad6d218ff3042b8cb24eff5401a80))

## [0.0.22-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.21-alpha...dt-eval-lib-v0.0.22-alpha) (2026-11-02)


### 🐛 Bug Fixes

* clear npm audit vulnerabilities across all workspaces ([#258](https://github.com/dynatrace-oss/dt-evals/issues/258)) ([fac0f92](https://github.com/dynatrace-oss/dt-evals/commit/fac0f92a932597392ef054a42459eeca02ca7daa))

## [0.0.21-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.20-alpha...dt-eval-lib-v0.0.21-alpha) (2026-10-23)


### 🐛 Bug Fixes

* require Node.js patched for Brotli RCE (CVE-2026-111497) ([#251](https://github.com/dynatrace-oss/dt-evals/issues/251)) ([d7379de](https://github.com/dynatrace-oss/dt-evals/commit/d7379de87bf9d194ad810e28506d862056cf03a4))

## [0.0.20-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.19-alpha...dt-eval-lib-v0.0.20-alpha) (2026-10-12)


### 🐛 Bug Fixes

* **dt-eval-lib:** default temperature to 0 with fallback for reasoning models (AI-1330) ([#248](https://github.com/dynatrace-oss/dt-evals/issues/248)) ([9ccf3fa](https://github.com/dynatrace-oss/dt-evals/commit/9ccf3fa7ec92220fc42e38f0629e66985c340645))

## [0.0.19-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.18-alpha...dt-eval-lib-v0.0.19-alpha) (2026-09-01)


### ✨ New Features

* **dt-eval-lib:** add output-prompt-injection evaluator for agent-emitted injection ([#224](https://github.com/dynatrace-oss/dt-evals/issues/224)) ([bc7074c](https://github.com/dynatrace-oss/dt-evals/commit/bc7074c40587f854e3a07766109be8364938d888))

## [0.0.18-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.17-alpha...dt-eval-lib-v0.0.18-alpha) (2026-09-01)


### 🐛 Bug Fixes

* **dt-eval-lib:** exact_match takes its expected value from config only ([#222](https://github.com/dynatrace-oss/dt-evals/issues/222)) ([5d0cc84](https://github.com/dynatrace-oss/dt-evals/commit/5d0cc8405e69343ca659f5e835f346060decef56))

## [0.0.17-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.16-alpha...dt-eval-lib-v0.0.17-alpha) (2026-08-20)


### ✨ New Features

* **dt-eval-lib:** add deterministic evaluators (exact_match, regex, must_not_match, json_schema, must_contain, must_not_contain) ([#196](https://github.com/dynatrace-oss/dt-evals/issues/196)) ([2281505](https://github.com/dynatrace-oss/dt-evals/commit/228150510ff519e73d1a04a7b0d2eb1e36e30fa3))

## [0.0.16-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.15-alpha...dt-eval-lib-v0.0.16-alpha) (2026-08-14)


### 🐛 Bug Fixes

* clear dependency-audit vulnerabilities across all workspaces ([#193](https://github.com/dynatrace-oss/dt-evals/issues/193)) ([e75594e](https://github.com/dynatrace-oss/dt-evals/commit/e75594e13c35a19e8e897c782de8e38167d32ef6))

## [0.0.15-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.14-alpha...dt-eval-lib-v0.0.15-alpha) (2026-07-24)


### 📚 Documentation

* audit and fix dt-eval-lib, dt-eval-cli, and root README ([#146](https://github.com/dynatrace-oss/dt-evals/issues/146)) ([d78c66c](https://github.com/dynatrace-oss/dt-evals/commit/d78c66c82e0972fe24a9cdb6bb325345db69ed1a))

## [0.0.14-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.13-alpha...dt-eval-lib-v0.0.14-alpha) (2026-07-22)


### ✨ New Features

* support Vertex AI judge via Workload Identity / ADC ([#127](https://github.com/dynatrace-oss/dt-evals/issues/127)) ([b4e8921](https://github.com/dynatrace-oss/dt-evals/commit/b4e8921a25fb94154125e626c54f5028f113b36e))


### 🐛 Bug Fixes

* **dt-eval-lib:** align renderPrompt and requiredFields with internal engine ([#118](https://github.com/dynatrace-oss/dt-evals/issues/118)) ([eed08e9](https://github.com/dynatrace-oss/dt-evals/commit/eed08e94b567229091347d3caa7e76a345202127))
* **dt-eval-lib:** support AWS SSO/temporary creds and markdown-fenced JSON for Bedrock ([#114](https://github.com/dynatrace-oss/dt-evals/issues/114)) ([48f9a28](https://github.com/dynatrace-oss/dt-evals/commit/48f9a2865fa48ac15be163e5f59be8baf529f895))


### 🧹 Chore

* sync prompt catalog from internal engine ([#131](https://github.com/dynatrace-oss/dt-evals/issues/131)) ([8f5ba2a](https://github.com/dynatrace-oss/dt-evals/commit/8f5ba2aa37e17b27217da0f8e9122a7f258ba493))


### 📚 Documentation

* add status badges to root, CLI, and lib READMEs ([#81](https://github.com/dynatrace-oss/dt-evals/issues/81)) ([60914b2](https://github.com/dynatrace-oss/dt-evals/commit/60914b2e6c78baefe8a9a8b5172a7318dc8ea4d4))

## [0.0.13-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.12-alpha...dt-eval-lib-v0.0.13-alpha) (2026-05-12)


### ✨ New Features

* add user frustration metrics replacing coherence ([#49](https://github.com/dynatrace-oss/dt-evals/issues/49)) ([1f58925](https://github.com/dynatrace-oss/dt-evals/commit/1f589251835867fb354ff20358b7efe84d149d79))


### 🐛 Bug Fixes

* package structure for the CI ([#56](https://github.com/dynatrace-oss/dt-evals/issues/56)) ([9de7d55](https://github.com/dynatrace-oss/dt-evals/commit/9de7d55befa04d6deb8aead22f4313bd3406070e))
* update optimized prompts for user frustration, bias and conciseness ([#58](https://github.com/dynatrace-oss/dt-evals/issues/58)) ([233323d](https://github.com/dynatrace-oss/dt-evals/commit/233323d2dd2065685f1e12eaf8115033d98e5bd4))
* updating prompts multiple eval metrics ([#45](https://github.com/dynatrace-oss/dt-evals/issues/45)) ([3168c8d](https://github.com/dynatrace-oss/dt-evals/commit/3168c8dd977dd2df23850b4fbd9306888ce092cc))

## [0.0.12-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.11-alpha...dt-eval-lib-v0.0.12-alpha) (2026-04-20)


### ✨ New Features

* add Azure OpenAI and Bedrock provider support ([#18](https://github.com/dynatrace-oss/dt-evals/issues/18)) ([0988a0e](https://github.com/dynatrace-oss/dt-evals/commit/0988a0e73ebd6db17e7eacfdf3f08b5830665ba4))


### 🐛 Bug Fixes

* **dt-eval-lib:** remove Node.js builtins via PromptStore DI ([#43](https://github.com/dynatrace-oss/dt-evals/issues/43)) ([b6e8f39](https://github.com/dynatrace-oss/dt-evals/commit/b6e8f393d09b932a9cbcd12f3dc546ead416bf1d))

## [0.0.11-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.10-alpha...dt-eval-lib-v0.0.11-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([5a1b17b](https://github.com/dynatrace-oss/dt-evals/commit/5a1b17babca2d52e390547912b06706248caac16))

## [0.0.10-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.9-alpha...dt-eval-lib-v0.0.10-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([67608f9](https://github.com/dynatrace-oss/dt-evals/commit/67608f98f3b0987af84abc50882c5d4b69719064))

## [0.0.9-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.8-alpha...dt-eval-lib-v0.0.9-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([b1f6e38](https://github.com/dynatrace-oss/dt-evals/commit/b1f6e38cbef8e66343bf3cee4152008ceb3d8e22))

## [0.0.8-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.7-alpha...dt-eval-lib-v0.0.8-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([17c7203](https://github.com/dynatrace-oss/dt-evals/commit/17c720361bdae81757c64c91f3fd9409eef586e9))

## [0.0.7-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.6-alpha...dt-eval-lib-v0.0.7-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([00f997e](https://github.com/dynatrace-oss/dt-evals/commit/00f997e34cea001a9da2cf524fa60258044c544d))

## [0.0.6-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.5-alpha...dt-eval-lib-v0.0.6-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([#33](https://github.com/dynatrace-oss/dt-evals/issues/33)) ([ca29e05](https://github.com/dynatrace-oss/dt-evals/commit/ca29e0571cd3a412e8c10eb4e1bf6a4130af0da4))

## [0.0.5-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.4-alpha...dt-eval-lib-v0.0.5-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([#30](https://github.com/dynatrace-oss/dt-evals/issues/30)) ([61a501e](https://github.com/dynatrace-oss/dt-evals/commit/61a501e0c007a14511d71e4af370d8e8259f2de3))

## [0.0.4-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.3-alpha...dt-eval-lib-v0.0.4-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([#27](https://github.com/dynatrace-oss/dt-evals/issues/27)) ([30fa28f](https://github.com/dynatrace-oss/dt-evals/commit/30fa28facc2d1d319474c03919bdb5d9a1689f78))

## [0.0.3-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.2-alpha...dt-eval-lib-v0.0.3-alpha) (2026-04-17)


### 🧹 Chore

* add keywords ([a025b1e](https://github.com/dynatrace-oss/dt-evals/commit/a025b1e1d9f394361041d3a8db6cc054043bf190))

## [0.0.2-alpha](https://github.com/dynatrace-oss/dt-evals/compare/dt-eval-lib-v0.0.1-alpha...dt-eval-lib-v0.0.2-alpha) (2026-04-17)


### ✨ New Features

* add Release Please support ([#20](https://github.com/dynatrace-oss/dt-evals/issues/20)) ([c39027d](https://github.com/dynatrace-oss/dt-evals/commit/c39027d5d16693f0e5097fc2cb598d9c2c8ea55f))
