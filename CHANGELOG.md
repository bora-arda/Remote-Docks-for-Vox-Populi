# Changelog

## v1.1.0

- Added Max Dock Range (1–5 hexes, default 5) to Advanced Setup.
- EUI compatibility files are now supplied by Remote Docks through its EUI dependency; no manual EUI file replacement is required.
- Updated anchor artwork, fixed clipping and compression artifacts, and improved icon refresh and city-selection state.
- Retained the tested R5 DLL and existing dock mechanics.

### Validation and limitations
- Range 3, selection, pillage/repair, ship production/purchase, save/load and corrected icons passed maintainer tests.
- Range 1 and 5, AI behavior and all UI refresh scenarios were not independently validated.
- World Congress assertion during an all-tech FireTuner test remains unexplained.
- Requires VP 5.4.8 with EUI, standard Windows DLL, single-player. Start a new game when upgrading from v1.0.0.
