# City of Heroes Server - `.ctm` File Information

This document provides information about the role and expected location of `.ctm` files in the City of Heroes server environment.

## What are `.ctm` files?

The `.ctm` files are client-side game data files that define various game elements, including:

*   **Costumes:** Character costume sets and their components.
*   **Powers:** Power customization options.
*   **Colors:** Color palettes for costumes and other game elements.
*   **Tailor Costs:** The costs for using the in-game tailor.

These files are **not** part of the server source code and are not included in this repository. The server reads these files at runtime to load the necessary game data.

## Expected File Locations

The server expects to find the `.ctm` files in a directory structure that is relative to the server's execution directory. This structure typically mirrors the game client's data directory. To set up a server, you will need to obtain the game client data and place it in a location accessible to the server.

Based on the server source code, here are some of the expected paths for the `.ctm` files:

*   `Menu/PowerCustomization/powercustomizationcost.ctm`
*   `Menu/Costume/costume.ctm`
*   `Menu/Costume/Localized/Costume.ctm`
*   `Menu/Costume/Localized/Common/supergroupEmblem.ctm`
*   `Menu/Costume/ColorPalettes/supergroupColors.ctm`
*   `Menu/Costume/TailorCost.ctm`
*   `Menu/Costume/Common/Auras/Female/AuraNone.ctm` (and other aura files)
*   `Regions.ctm`
