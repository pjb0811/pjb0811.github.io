# pjb0811.github.io

## 0.2.5

### Patch Changes

- 9d5c780: Update `@jbpark/ui-kit` to 11.0.0. The footer no longer overlaps the last project card when the content is taller than the window.

## 0.2.4

### Patch Changes

- 705fb53: Add the missing npm link for live-editor so its npm version badge and link render like the other projects.

## 0.2.3

### Patch Changes

- 1881055: Fix the live-editor demo link, which pointed to an unrelated third-party project (live-editor.vercel.app) instead of the actual live-editor deployment (live-editor-lab.vercel.app).

## 0.2.2

### Patch Changes

- fe60107: Add ui-kit and use-hooks demo links, fix the broken live-editor demo link, and correct the live-editor description's inaccurate "sandboxed for safety" claim.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-07-23

### Changed

- Update @jbpark/ui-kit to version 2.11.0

## [0.2.0] - 2026-07-23

### Added

- Import Space component from @jbpark/ui-kit
- Wrap navigation links in Space component for improved spacing

### Changed

- Update @jbpark/ui-kit dependency to version 2.10.0
- Change navigation links to use Typography.Link component

## [0.1.0] - 2026-07-23

### Added

- Add changelog automation script
- Add GitHub Actions workflow for changelog updates
- Add manual release workflow

### Changed

- Change default branch from master to main in deploy workflow
