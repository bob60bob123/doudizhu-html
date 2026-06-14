# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Online multiplayer (peer-to-peer via WebRTC)
- Configurable AI difficulty
- Replay system
- Achievement / statistics dashboard

## [1.0.0] - 2026-06-14

### Added
- Initial public release
- Art Deco Shanghai casino theme (crimson, gold, jade palette)
- Complete Dou Dizhu game logic: dealing, bidding, playing, scoring
- Full card type support: single, pair, triple, triple+single, triple+pair,
  straight, pair straight, plane, plane+wings, bomb, rocket
- Strategic AI opponents with card counting, team cooperation, and smart
  bomb/rocket timing
- Web Audio API procedural sound effects (deal, play, pass, bomb, rocket)
- Chinese voice announcements via SpeechSynthesis API
- Bidding system (1/2/3 points) with multiplier-based scoring
- Bomb/rocket doubles the current bet
- Responsive layout (desktop, tablet, mobile)
- GitHub Pages auto-deploy workflow

### Notes
- Single-file HTML, zero dependencies (Google Fonts only)
- Modern browsers only (ES6+)
- See [README.md](./README.md) for usage and [SPEC.md](./SPEC.md) for design

[Unreleased]: https://github.com/<owner>/<repo>/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/<owner>/<repo>/releases/tag/v1.0.0
