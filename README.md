Here is my pathetic excuse for a personal site for the ROM hacking projects I've
done, am doing, or am interested in doing.

# <ins>A little about me</ins>
I have a bachelor's degree in computer engineering.

I'm a Japanese self-studier and "only" have a JLPT N3 certificate from December
2025\. "Only" N3 since I consider N2 to be the first level that really matters,
and because there's still much more for me to learn with the language.

* * *

# <ins>Released translation patches</ins>
## Otogirisou (Super Famicom)
- [Patch download](https://github.com/ButThouMust/otogirisou-english/releases/latest)
- [Source code](https://github.com/ButThouMust/otogirisou-tools)

## Kamaitachi no Yoru (Super Famicom)
- [Patch download](https://github.com/ButThouMust/kamaitachi-sfc-english/releases/latest)
- [Source code](https://github.com/ButThouMust/kamaitachi-sfc-english)

* * *

# <ins>Games I'd be interested in hacking</ins>
- Mr. Driller G (PS1)
- Getsumen no Anubis (SFC) - somewhat interested

* * *

# <ins>Games I've dug around in</ins>
These are somewhat sorted by priority, from highest to lowest.

## Machi: Unmei no Kousaten (PS1)
Yes, really. I made font and script dumpers for this, and filled in the table
files as I played through the game. IDing every character in each text encoding
was a huge pain in the butt. Each possible combination of protagonist and day
uses its own unique encoding! Same of the menu text.

Having finished the game with all the endings, I completely understand both why
Machi is so highly regarded in Japan, and why no fan translation has appeared
yet for it. One protagonist's story has several *virtually untranslatable*
text passages, that depend on reading Japanese text in specific ways.

## Otogirisou Sosei-hen (PS1)
Font identified. Proprietary graphics decompressor (flavor of LZSS) created.
Script dumper program hopefully finished. I have a script dump but have not
tried to create a text reinserter.

I don't have any major experience with PS1 hacking but have published a
[Github repo](https://github.com/ButThouMust/otogirisou-ps1) with a handful of
my findings with looking at the game's code in Ghidra. Please contact me if you
would like to contribute to it or use it as a base for a project!

## YaruDora series (PS1)
I don't know how serious of a project this will become, but this probably
deserves its own page/repo someday.

### About the games
A basic synopsis if you're not familiar: YaruDora (やるドラ, roughly "a drama
that you do," as opposed to one you simply watch) is a series of visual novels
from a developer you probably wouldn't guess was a second-party Sony dev by name
alone: Sugar & Rockets. They are fully voiced (minus the protagonists of the
first two games) and fully animated, courtesy of Production IG.

Some famous voice actresses lent their talents to the games:
- **Double Cast**: Akiko Hiramatsu (Mitsuki), the late Yuko Mizutani (Haruka)
- **Kisetsu o Dakishimete**: Yuka Imai (Mayu), Kotono Mitsuishi (Tomoko)
- **Sampaguita**: Megumi Hayashibara (Maria)
- **Yukiwari no Hana**: Noriko Hidaka (Kaori)

The four PS1 games are all separate stories but have the common themes of being
set in a particular season, and being about a college student who has a fateful
encounter with an amnesiac woman. There are two other games on PS2: Scandal, and
a two-part game based on Blood The Last Vampire. All the games minus Scandal
would get rereleased on PSP.

Note: [Double Cast](https://www.romhacking.net/translations/5777/) and
[Sampaguita](https://github.com/Eight-Mansions/yarudora_3_psp) on PSP have
English fan translation patches. I learned of this after finishing Double Cast
PS1. I think, had I known about the patches before buying my copies, I still
would have gotten the much more affordable PS1 releases (~$15 each vs ~$100
each).

### Hacking progress
I own Double Cast (100.00%) and Kisetsu o Dakishimete (all endings viewed) on
PS1. I started with digging around in Double Cast because I finished it first,
but also looked in Kisetsu once I had most of the endings.

In light of how Cargodin, the translator for the aforementioned PSP patches, has
said a similar project for Yukiwari no Hana has stalled but has a complete story
translation ([source](https://www.romhacking.net/forum/index.php?msg=325961)),
I think I would like to focus on looking at Kisetsu o Dakishimete.

I determined the text encoding and found which files contain the scenario text.
This was enough information for me to make a basic text dumper, for just the
text without the pointers. More on the pointers later.

I confirmed two suspicions of mine that Sugar & Rockets reused file formats and
code between the games (Sony published all four in 1998), and that my script
file dumper for Double Cast should also work for Kisetsu. But I can't say for
sure about Sampaguita and Yukiwari no Hana until I buy copies of them, rip them,
and examine their files.

I was able to intuit the text pointers' format (16-bit intra-file offsets).
They exist within part of the text files that I think is "scripting data,"
separate from the text. Ideally, I would replicate the game's "parse scripting
data" code in the dumper, to give more fine control over how the game syncs up
text, graphics, FMVs, etc. However, Ghidra revealed that the format is much more
complicated than I thought it would be. As a stopgap, my dumper currently gets
all start offsets of strings, collects possible text pointer values from the
scripting data, and cross references these two data sets. I would imagine there
must be pointers for the scripting data as well (do choices, jump to scripting
data based on progress flags, etc.), but I have not looked into this yet.

One complication for rebuilding the disc images: the audio files for the voice
acting use not just a non-standard XA format, but also an unusual data layout on
the disc. It is common for XA files in a directory to have a start sector in the
middle of previous XA files. Their start sectors can even be only 1 sector after
the start of the previous XA file.

## Kamaitachi no Yoru Tokubetsu-hen (PS1)
Some of the script files are compressed. Ghidra's decompilation of the relevant
decompression ASM was really long and complicated, and so I decided to put that
off for another day.

## Mr. Driller A (GBA)
This has my favorite version of the series's Dristone mode. I've identified a
decent amount of the text but haven't gotten around to making text dumpers.

## Valkyrie no Bouken in Namco Anthology 2 (PS1)
I figured out where the text is and have a basic idea of where to look for the
pointers, but haven't gotten around to doing a script dumper.

## Magic Knight Rayearth 2nd: The Missing Colors (GB)
I had played this in Japanese and like this the best of the Rayearth games
besides the one on Saturn. It's still a bit simplistic for a JRPG, though. I was
disappointed to find that the script in the existing translation patch had to be
greatly compromised to fit, because the patch creator couldn't repoint the text.

I dug around in this and found a decent amount of text in it, but I won't be too
upset if another group has/had made more signifcant progress in it than me.
