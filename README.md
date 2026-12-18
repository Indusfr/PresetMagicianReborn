# Preset Magician Reborn

*[Version française plus bas](#version-française)*

Preset Magician Reborn creates NKS presets (Komplete Kontrol, Maschine) from the presets of plugins that are not NKS-ready. It continues [PresetMagician](https://github.com/PresetMagician/PresetMagician) by Felicia Hummel, unmaintained since January 2020.

**Status: early work.** The code in this repository is still the original PresetMagician 0.9.x (Windows, .NET Framework 4.7.2, WPF, VST2 only). The plan:

- Windows and macOS (Linux is not targeted: Komplete Kontrol and Maschine do not run there);
- .NET 8 with an Avalonia interface, and an out-of-process plugin host in C++ (VST2, VST3, AU);
- preset readers as extensions that anyone can write outside the application, in .NET or Lua.

## Building the original code

- Visual Studio 2022 with the C++ and C# desktop workloads
- Clone with submodules: `git clone --recurse-submodules`
- Provide `aeffect.h` and `aeffectx.h` (VST 2.x interface) in `common/`
- Run `.paket/paket.exe install`, then open `PresetMagician.sln`

## Licence

Preset Magician Reborn is distributed under the GNU Affero General Public License v3 ([LICENSE](LICENSE)) with an additional permission for extensions ([EXTENSION-EXCEPTION.md](EXTENSION-EXCEPTION.md)): extensions that use only the Extension SDK may be distributed under any licence.

The original PresetMagician code is © 2020 Felicia Hummel under the MIT licence; its notice is kept in [LICENSE-PresetMagician-MIT](LICENSE-PresetMagician-MIT).

---

## Version française

Preset Magician Reborn crée des presets NKS (Komplete Kontrol, Maschine) à partir des presets de plugins qui ne sont pas compatibles NKS. Il prend la suite de [PresetMagician](https://github.com/PresetMagician/PresetMagician) de Felicia Hummel, abandonné depuis janvier 2020.

**État : début du travail.** Le code de ce dépôt est encore celui de PresetMagician 0.9.x (Windows, .NET Framework 4.7.2, WPF, VST2 seulement). Ce qui est prévu :

- Windows et macOS (pas Linux : Komplete Kontrol et Maschine n'y fonctionnent pas) ;
- .NET 8 avec une interface Avalonia, et un hôte de plugins en C++ dans un processus séparé (VST2, VST3, AU) ;
- des lecteurs de presets en extensions que chacun peut écrire hors de l'application, en .NET ou en Lua.

## Licence

Preset Magician Reborn est distribué sous GNU Affero General Public License v3 ([LICENSE](LICENSE)) avec une permission additionnelle pour les extensions ([EXTENSION-EXCEPTION.md](EXTENSION-EXCEPTION.md)) : une extension qui n'utilise que le SDK d'extensions peut être distribuée sous n'importe quelle licence.

Le code d'origine de PresetMagician est © 2020 Felicia Hummel sous licence MIT ; sa notice est conservée dans [LICENSE-PresetMagician-MIT](LICENSE-PresetMagician-MIT).
