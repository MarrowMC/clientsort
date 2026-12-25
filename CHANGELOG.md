# Changelog

## Unreleased

Initial unofficial Marrow port of `TerminalMC/ClientSort` `v3.106.0+26.4.1` (`e29dbdf2319abddcad4b84c3e2f8138d89cc16ea`) for Minecraft `26.4.1`. Release `v0.0.1` is held until all `blocked` rows in `PARITY.md` are resolved on Marrow core and verified with full live container gameplay E2E.

### Highlights

- Zero-allocation sorting, scoping, and click-sequence planning for Sort, Fill Stacks, Restock, and Transfer.
- Full 7-tab native Minecraft options screen (`/clientsort`) with live light and dark 13x13 button sprite preview and `config/clientsort.bcfg` persistence.
- Bounded binary C2S/S2C protocol codecs with hardened server-side validation, rate limiting, and atomic bijection checks.
