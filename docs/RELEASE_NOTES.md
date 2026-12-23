**For Minecraft 26.4.1 (beta).** On 26.3, keep using 0.1.1-beta.1.

- Ported to Minecraft 26.4.1, for NeoForge 26.4.1.5-beta or newer and Fabric with Fabric API 0.170.1+26.4.1 or newer. Every feature of the 26.3 version is there.
- The check for vanilla terrain now also looks at the aquifers, so a terrain mod that only changes those is recognised.
- With the mod on and off, a test world has the same structures: 0 differences on NeoForge and on Fabric, with and without C2ME, with five structure mods installed.

**Not tested on 26.4.1**

- UltraTerraForged and Repurposed Structures.
- Speed. The numbers on the project page were measured on Minecraft 26.3.

**Known Minecraft problem**

With large structure packs, Minecraft 26.4.1 itself can hang while it creates a new world ("Requested chunk unavailable during world generation" in the log). It happens without this mod too. If a new world hangs, stop the game or server and start again; it can take a few tries.
