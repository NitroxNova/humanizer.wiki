```mermaid
flowchart TD
    hz_import[Humanizer Import Plugin - requires Main Humanizer Plugin]
    mpfb2assets[Can download equipment, materials and targets from static.makehumancommunity.org/assets/assetpacks.html] --> hz_import
    mpfb2[MPFB2 - MakeHuman Plugin For Blender2 - all exported files are plaintext] --> mhclo[MakeClothes - MHCLO and MHMAT files] --> hz_import
    mpfb2 --> target[MakeTarget - target files] --> hz_import 
    materials[Custom Material3Ds and HumanizerOverlays, made in Godot] --> hz_import
    mixamo[FBX animations from Mixamo.com] --> hz_import
    hz_import --> zip_export[Package resource and data files into ZIPs] --> humanizer[Main Humanizer Plugin v3 - requires humanizer_assets]
    
```