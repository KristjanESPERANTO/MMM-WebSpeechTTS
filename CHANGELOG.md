# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [0.1.4](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.1.3...v0.1.4) (2026-12-03)

### Added

* **config:** add module config schema ([92e0cf4](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/92e0cf46506d726122a8679d7a1a85bf11b49301))

### Chores

* convert changelog config to mjs ([3d798df](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/3d798df17f271664aaf9cdd15e7b9c36a8785d60))
* update devDependencies ([9f603a6](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/9f603a655d10cff9227dfbfa3393ac6bf7230c5e))

### Code Refactoring

* adapt code base to new linter rules ([c5b6b11](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/c5b6b110992b4e5de817ecab692674b4bb96a6f3))

## [0.1.3](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.1.2...v0.1.3) (2026-10-11)

### Fixed

* **keyboard:** ignore shortcuts during input ([267f49a](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/267f49ac756291236a4f2b53eeafef12b3a57120))
* **tts:** ignore stale speech events ([b4c2b07](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/b4c2b075408db8fbe8e139f18bf720db12a07a06))
* **tts:** render speech text safely ([7abd138](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/7abd138786edc358432e4bc0049883e0c416532f))

### Documentation

* **readme:** add custom producer example ([0cb347b](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/0cb347b8acefc55ffeca3d72c730c9572debf606))
* **readme:** prioritize roadmap items ([b6301d8](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/b6301d86c2a5b3bd988d6be899f96df36d7330d3))

### Chores

* update automated tests workflow ([1a9667c](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/1a9667c339c73a8368db55771106812f74a2f230))
* update devDependencies ([904fbf2](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/904fbf2e0641bc610e5e3fd853d24b4db3507f65))

### Tests

* add unit tests and CI check ([e53c949](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/e53c9492237edabd8699ae78b606d339c1486aab))

## [0.1.2](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.1.1...v0.1.2) (2026-07-21)

### Documentation

* add demo script command ([f85476f](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/f85476fe53e7cd8c939bb0beddb3a972860024ff))

### Chores

* add trailing comma and indentation to config example ([d346c28](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/d346c28499c8888cb57c0e886f0a75674ad89ac5))
* rename and sort stylistic rules ([c3c71f9](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/c3c71f982bc67387d5d544af3190bfe9f94b9cc4))
* reorder dependencies in package.json ([9468031](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/946803172f1c9653285172c7fba46619a22a4e2e))
* show available keys in demo ([869c56e](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/869c56ef9b022300286e36324f724e15c8e865ba))
* update actions/checkout to v7 ([7d98c22](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/7d98c227f9aade2337ce2773c9e4f2246c4c4e66))
* update cspell config ([3bf7513](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/3bf75136832187b53f5622a092c53c6c1beaab34))
* update devDependencies ([aa0e66d](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/aa0e66d652fdeb90986af34ae636d33543f98db3))
## [0.1.1](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.1.0...v0.1.1) (2026-01-20)


### Documentation

* update README with installation instructions for Piper TTS and clarify speech-dispatcher usage ([49958a7](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/49958a7f31cb2951f44e37822b3a9a1ebfe870a4))


### Chores

* add demo config and script ([f0e6a87](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/f0e6a8721366e27693995dfae957840e81e3fd38))
* add release automation with commit-and-tag-version ([da44d5b](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/da44d5ba8a2dd6e3263066e56269342aef912279))
* change runner from ubuntu-latest to ubuntu-slim in CI workflow ([cfda17a](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/cfda17adf8ce56c8a0416ec8561a35a296444caf))
* optimize GitHub Actions workflow timeout ([e6c5821](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/e6c5821a4b2cb52631cbf0a1ec9ac44088a74973))
* replace husky with simple-git-hooks for pre-commit linting ([a7989d9](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/a7989d9e0803e4c16085f409900853012476b7a5))
* update devDependencies ([444936a](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/444936ac51ea4337bf018d126b7592a83b3ca6b8))
* update github actions ([78899eb](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/commit/78899ebf6ef92d907fb8b3d7bd194c7ae1464ea0))

## [0.1.0](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.10...v0.1.0) - 2025-10-08

### Changed

- chore: update actions/checkout to v5 in automated tests workflow
- chore: update actions/setup-node to v5 in automated tests workflow
- chore: update devDependencies
- refactor: improve architecture and features

## [0.0.10](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.9...v0.0.10) - 2025-06-09

### Changed

- chore: add `type` to `package.json`
- chore: remove `markdownlint`
- chore: update devDependencies

## [0.0.9](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.8...v0.0.9) - 2025-05-03

### Changed

- chore: refactor ESLint config to use `defineConfig` and add plugins for json and markdown
- chore: update devDependencies
- chore: use `node --run` instead of `npm run`
- docs: update start commands since the old ones don't work on wayland

## [0.0.8](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.7...v0.0.8) - 2025-04-21

### Changed

- chore: update ESLint configuration to use new import plugin structure
- chore: update devDependencies
- docs: adapt 'npm install' description for consistency with other modules

## [0.0.7](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.6...v0.0.7) - 2025-03-21

### Added

- Add CHANGELOG.md

### Changed

- chore: Update devDependencies

## [0.0.6](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.5...v0.0.6) - 2025-02-27

## [0.0.5](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.4...v0.0.5) - 2024-12-10

## [0.0.4](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.3...v0.0.4) - 2024-12-02

## [0.0.3](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.2...v0.0.3) - 2024-11-04

## [0.0.2](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/compare/v0.0.1...v0.0.2) - 2024-01-01

## [0.0.1](https://github.com/KristjanESPERANTO/MMM-WebSpeechTTS/releases/tag/v0.0.1) - 2022-02-20

Initial release.
