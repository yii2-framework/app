# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.2.1 Under development

- chore: update `.gitattributes` and build workflow to ignore docs directory; remove outdated cookbook documentation.
- feat: add the `skills` layer, which synchronizes agent skills with `llm/skills` on every Composer install and update.

## 0.2.0 December 20, 2026

- fix: add YAML front matter to configuration files for consistency.
- fix(metadata): update `.editorconfig` and `.gitignore` for improved consistency and clarity.
- feat(app): add support for `UIAwesome\Html\Svg\Svg` component in footer and theme toggle components.
- chore(app): clarify the `@extends` annotations in the controllers.
- fix(metadata): remove outdated GitHub templates and funding information; use templates and funding from organization level.
- feat(metadata): update configuration files and documentation for improved development workflow.
- fix(docs): add copyright and license information to various files for compliance.
- fix(dependencies): update `php-forge/foxy` version and add missing composer assets in `package.json`.
- fix(dependencies): remove outdated composer asset dependencies from `package.json`.
- feat(dev): add `php-forge/coding-standard` to development dependencies for code quality checks.
- fix(docs): add section for automated refactoring using `Rector` in testing documentation.
- feat(linters): add `.codespellrc` configuration to skip specific files and directories for spell checking.
- fix(dependencies): update PHP requirement to `8.2` in `composer.json` and adjust PHP versions in `build.yml`.
- feat!: replace the hand-maintained application with a manifest that Composer assembles from the starter and its layers.
- fix(license): remove `SPDX-License-Identifier` from `LICENSE` file.
- ci: add the `security` workflow, which runs Gitleaks and Zizmor on every pull request and push.

## 0.1.2 October 08, 2025

- fix(docs): update workflows and documentation for improved CI/CD processes and feature clarity.
- feat(docs): add `Super-Linter` badge to `README.md` for enhanced CI visibility.
- fix(docs): correct indentation in console configuration section of `README.md`.

## 0.1.1 September 03, 2025

- fix: move badges for latest stable version and total downloads in `README.md` to `Installation` section.
- fix(app): add `Available stacks` section with `RoadRunner` badge to `README.md`.
- fix: remove `yiisoft/yii2-symfonymailer` dependency from `composer.json`.
- fix(app): update PHPStan annotations and add container configuration file.
- fix(app): add container configuration to `console` app setup.
- fix(app): update `README.md` with new Packagist badges and improve structure.
- fix(app): remove redundant `Basic usage` section from `README.md`.
- fix(app): update `README.md` to reorganize `Package information` and add latest stable version badge.
- fix(app): update section title `Available stacks` and improve badge formatting in `README.md`.
- fix(app): update section title to `Available deployment options`, group stacks by type, and add Apache entry in `README.md`.
- fix(app): update badge label from `PHPUnit` to `Codeception` in `README.md`.
- fix(docs): update allowed IPs in configuration for development purposes in `configuration.md`.
- fix(app): add missing config path to ECS configuration in `ecs.php`.
- fix(docs): improve clarity in deployment options description and add `Nginx` badge in `README.md`.
- fix(docs): update `README.md` to include `FrankenPHP` badge for classic web server setup.

## 0.1.0 August 31, 2025

- feat: initial development release.
