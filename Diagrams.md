```mermaid
flowchart TD
    hz_import[Humanizer Import Plugin - requires Main Humanizer Plugin]
    mpfb2assets[Can download equipment, materials and targets from static.makehumancommunity.org/assets/assetpacks.html] --> hz_import
    makeclothes[MPFB2 MakeClothes] --> mhclo[MHCLO and MHMAT files] --> hz_import


```