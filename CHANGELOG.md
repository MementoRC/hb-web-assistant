# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.4](https://github.com/MementoRC/hb-web-assistant/compare/v0.1.3...v0.1.4) (2026-12-08)


### Bug Fixes

* **ci:** bootstrap the release tag on first promotion ([#85](https://github.com/MementoRC/hb-web-assistant/issues/85)) ([00f0f17](https://github.com/MementoRC/hb-web-assistant/commit/00f0f177801a106cbcddc43a5014a5ea315ad993))
* **ci:** harden promoted-release tagging per review ([2847b3f](https://github.com/MementoRC/hb-web-assistant/commit/2847b3f86af441ee284caaad23cd96b49196634c))
* **ci:** harden promotion tagging and move Branch Policy to its own workflow ([#83](https://github.com/MementoRC/hb-web-assistant/issues/83)) ([b2e2edf](https://github.com/MementoRC/hb-web-assistant/commit/b2e2edf8468c577d03a999f4d5b7d0ac0094290f))
* **ci:** harden the main-only release tagging step ([#81](https://github.com/MementoRC/hb-web-assistant/issues/81)) ([8199421](https://github.com/MementoRC/hb-web-assistant/commit/8199421595f62435f0693bc7885311e384368fd7))
* **ci:** match release PR title by suffix when relabelling ([6708667](https://github.com/MementoRC/hb-web-assistant/commit/67086671ac7b307f8f6f0115b98e4bfe22618877))
* **ci:** tag releases on main via gh release create ([997e212](https://github.com/MementoRC/hb-web-assistant/commit/997e2123fb6ea944e048ac9e4ae0d2a09a0e8d0f))
* **ci:** tag releases on main via gh release create ([d71347d](https://github.com/MementoRC/hb-web-assistant/commit/d71347d54b27c75d1791f7b06c8da3e151b98997))
* **ci:** tag the development parent of the promotion merge ([#82](https://github.com/MementoRC/hb-web-assistant/issues/82)) ([8066b2d](https://github.com/MementoRC/hb-web-assistant/commit/8066b2dddea8cc8f79620ccbcca824f1b3669c98))

## [Unreleased]

### Added
- Initial scaffold: pyproject.toml, pixi.toml, CI workflow, pre-commit configuration
- Skeleton package layout: web_assistant/__init__.py, __about__.py, throttler/
- Smoke test asserting import and version
- Apache-2.0 license

## [0.1.0] - 2026-05-17

### Added
- Repository scaffold for PR 1 (extracted from hummingbot.core.web_assistant + hummingbot.core.api_throttler)
