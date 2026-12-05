# Occultism: Abyss 1.3.1–1.3.3 Changelog

[简体中文](CHANGELOG-1.3.3.zh-CN.md)

**Upgrading an existing pentacle to 1.3.3**

Finish any active Abyss ritual before updating. Leave the glyphs and chalice in place, then open **Abyss → Abyssal Covenant Pentacle** in the Dictionary of Spirits and follow the projection to add the fixtures. If you already built the 1.3.2 layout, just replace any regular skeleton skulls with wither skeleton skulls. The [color layout guide](docs/abyssal-covenant-19x19.svg) shows their positions.

## 1.3.3 · Wither skeleton skull requirement

- Each of the four compass points now requires a **floor-mounted wither skeleton skull**. The book projection and layout guide show the required skull. All other fixture and offering bowl placement rules remain unchanged.

## 1.3.2 · Abyssal Covenant Pentacle fixtures

- The 19×19 pentacle shared by all six Abyss rituals gained eight candle positions around the chalice, eight soul lanterns in the middle ring, four skulls at the compass points, and four Spirit Attuned Crystals in the corners. This version accepted either regular or wither skeleton skulls.
- Candles may be any color, lit or unlit, including Occultism’s large candles. All fixtures stay in place between rituals. The layout leaves 224 open tiles at glyph height for offering bowls. The Abyssal Ancient Miner still requires ten offerings in ten separate bowls.
- The Dictionary of Spirits lists the materials and projects each fixture at its required position.

## 1.3.1 · Machine transport, battlefield and ritual fixes

- **Move a full machine in one piece.** Breaking an Abyssal Dimensional Mineshaft or Advanced Dimensional Battlefield drops a single machine item. Placing it restores its inventory, upgrade cards, pending output, work progress, and stored XP. Machines with an ME Export Upgrade reconnect through the network at their new location.
- **Fixed overlapping ritual ingredients.** When an offering could satisfy multiple recipe steps, the ritual reserves materials needed by later steps and continues consuming one offering at a time.
- **Corrected battlefield inputs and boss drops.** Creature slots accept only eligible spawn eggs and filled soul gems. Boss kills roll loot once. Ordinary creatures keep their luck bonus, and Looting Upgrade Cards retain their quantity multiplier.
- **Reduced work when mining ordinary blocks.** The legacy pentacle check now looks for affected structures only when a player breaks a legacy glyph, sacrificial bowl, or chalice.
