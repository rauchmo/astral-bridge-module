# Changelog

## [1.0.0] — 2026-03-23

### Added
- Initial release
- WebSocket connection to AstralBridge Python bridge with auto-reconnect
- Native Foundry rolls for D&D Beyond dice events: attack, damage, healing, skill checks, saving throws, initiative, death saves
- Attack roll target picker with AC comparison (HIT / MISS / CRIT)
- Damage confirmation dialog with crit doubling and multi-target support
- Healing target picker with HP capping
- Auto-sets initiative in the active combat tracker
- HP Sync — compares D&D Beyond max HP with Foundry actor on first roll per session
- Spell and weapon lookup via D&D 5e API (school, damage type, flavour text)
- Floating damage/heal numbers via Sequencer (optional)
- Automated Animations on hit (optional)
- Dice So Nice 3D dice for DDB rolls (optional)
- Combat turn tracking — sends active character back to bridge
