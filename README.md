# Gallium Nine Revival

Research project to revive, maintain, and potentially improve **Gallium Nine** after its removal from upstream Mesa.

## Background

Gallium Nine is a Gallium3D state tracker implementing Direct3D 9. It was used primarily with Wine (via wine-nine-standalone) to provide near-native performance for D3D9 applications on Linux with Mesa drivers, with very low CPU overhead compared to Wine's OpenGL translation path.

### History and Removal
- Originated around 2010–2014 by Joakim Sindholt, Christoph Bumiller, and later maintained by Axel Davy and others. Merged into Mesa mainline in late 2014.
- Provided excellent performance for older D3D9 games on Gallium drivers (especially useful on older hardware).
- Deprecated in Mesa 25.1 (April 2025) and removed in Mesa 25.2 (August 2025) due to lack of maintenance, bit-rot, and the superiority of DXVK (D3D9/10/11 on Vulkan) for modern systems.
- Original maintainer Axel Davy proposed ending the project in 2024, noting insufficient users and volunteers, and the maintenance burden on driver developers.
- Still potentially valuable for:
  - Very old hardware without good Vulkan support (e.g., older Radeon r300/r600, some embedded).
  - Specific low-CPU-overhead use cases.
  - Research into Gallium state trackers or alternative D3D paths.

The Wine-side standalone project lives at [iXit/wine-nine-standalone](https://github.com/iXit/wine-nine-standalone) (last major release v0.10 in Oct 2024).

## Project Goals

- Archive and document the last versions of the Gallium Nine state tracker code from Mesa.
- Explore feasibility of maintaining a fork or out-of-tree build of the Nine state tracker against modern Mesa.
- Investigate Wine integration (standalone DLL, proton compatibility, etc.).
- Research use cases on legacy hardware where DXVK is not viable.
- Collect benchmarks, compatibility reports, and potential improvements (e.g., NIR, better driver support).
- Serve as a hub for anyone interested in continuing Gallium Nine work.

## Related Resources

- Upstream Mesa (historical): https://gitlab.freedesktop.org/mesa/mesa
- Wine Nine Standalone: https://github.com/iXit/wine-nine-standalone
- Phoronix coverage of deprecation/removal (2025)
- Axel Davy's 2024 "end of the road" mailing list post

## Getting Started

This is currently a research and coordination repository. Contributions, notes, patches, or benchmarks are welcome via issues and PRs.

### Next Steps (ideas)
- Extract the last Nine code from a pre-25.2 Mesa tree.
- Set up a build system for out-of-tree Nine against current Mesa.
- Document installation with wine-nine-standalone on modern distros.
- Test matrix on old GPUs.

## License

Mesa and Gallium Nine code is under the MIT license (or equivalent open-source terms). Wine-related parts under LGPL. See original sources for exact licensing.

---

*Created as a research project to preserve and explore the future of Gallium Nine.*
