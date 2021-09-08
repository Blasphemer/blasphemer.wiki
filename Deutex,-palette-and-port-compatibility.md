## Building from source ##

Building the Blasphemer data into an IWAD that can be used with Heretic ports requires DeuTex.  A Makefile is included to invoke DeuTex with the needed settings; the actual script that the DeuTex software uses to construct the IWAD is in wadinfo.txt.

Once blasphem.wad has been created, you may need to rename it to heretic.wad for use with the engine of your choice.  The heretic.wad included in the source download is a skeletal file required by DeuTex and cannot be used for play.  

## DeuTex ##

DeuTex is an old but useful command line utility for manipulating .wad data files for the various games based on the Doom engine.  It is used in Blasphemer to compile the data into a format usable by game engines.

Ubuntu users can "sudo apt-get install deutex".

Other users may refer to http://www.teaser.fr/~amajorel/deutex to get the software.

DeuTex may warn that GIF support might go away.  Ignore it as it is an outdated message and no longer an issue.  

## Palette ##

Blasphemer's graphics use a customized 256-color palette; colors outside this palette will not appear correctly.  For ease of creating graphics for the project, both the source downloads and release downloads offer two palette files:

  * A .gpl palette file for The GIMP.
  * A .gif file that contains the palette both as its image and as a .gif palette that might be converted to a format convenient to other graphics programs.

NB: Most engines will probably expect the episode 2 finale screen to use a different palette than the one used by other graphics.  This particular resource is not currently a high priority, and the alternate palette could end up being a duplicate of the standard one.  

## Port Compatibility ##

In order to play Blasphemer, you'll need a Heretic engine.  Several options are available, but not all of them will provide a satisfactory experience.

## Latest known compatibility details ##

Blasphemer has been found to work with minor issues on the following engines:
  * ZDoom                - Might not have correct color effects
  * Vavoom               - Does not have correct invulnerability colors
  * Heretic+             - Will not have correct messages
  * Crispy-Heretic       - Incorrect transitions messages

Blasphemer has been found to have unacceptable problems on the following engines:
  * ReMood               - Prone to crashes (not Blasphemer specific)
  * Doomsday             - Does not recognize Blasphemer WAD. (Used to work.)

The following ports do not have required features to support Blasphemer:
  * Chocolate-Heretic    - No limit removal
  * HHeretic             - Sound issues, no limit removal
  * Eternity             - Incomplete support of Heretic features

We have no information on running Blasphemer under the following ports, but will be investigated soon:
  * Legacy (Only tested partially as a wad not an IWAD). Wand sound seems to play very quietly in comparison to other ports.
  * WHeretic (Doesn't seem to load for me as a wad). Haven't tested as an IWAD yet.

Blasphemer is planned to have support for the following ports in the future if it proves feasible, but currently does not:

  * Chocolate-Heretic: - a patch has been made for limit removing purposes, use at your own risk: http://www.geocities.ws/catodemos/blasphemer/chocolate-heretic-plus-dpf.patch
  * HHeretic