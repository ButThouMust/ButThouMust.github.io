Here is my pathetic excuse for a personal site for the ROM hacking projects I've
done, am doing, or am interested in doing. [Last update: December 30, 2026]

# <ins>A little about me</ins>
I have a bachelor's degree in computer engineering.

I'm a Japanese self-studier and "only" have a JLPT N3 certificate from December
2025\. "Only" N3 since I consider N2 to be the first level that really matters,
and because there's still much more for me to learn with the language.

All my projects have been and always will be untouched by generative AI. **I am
not affiliated with nor condone** any individuals who have taken my source code,
tools, translation files, etc. to give to generative AI as a basis for their own
translation projects.

* * *

# <ins>Released translation patches</ins>
## Otogirisou (Super Famicom)
- [<ins>Patch download</ins>](https://github.com/ButThouMust/otogirisou-english/releases/latest)
- [<ins>Source code</ins>](https://github.com/ButThouMust/otogirisou-tools)

## Kamaitachi no Yoru (Super Famicom)
- [<ins>Patch download</ins>](https://github.com/ButThouMust/kamaitachi-sfc-english/releases/latest)
- [<ins>Source code</ins>](https://github.com/ButThouMust/kamaitachi-sfc-english)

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

I have successfully inserted a test script with just the first few pages of
Ushio's story roughly translated, just as a proof of concept that text insertion
is indeed possible.

I've figured out everything you need to know about the font files' data format
to be able to insert a new font into the game.

## Otogirisou Sosei-hen (PS1)
I identified all the characters in the font and should have all the info I need
to be able to insert a new font. I can both dump the script and do basic script
reinsertion. All the different storage formats for menu text will be a pain to
take care of. I figured out a way to cut out the Machi demo's content, which
lets me roughly halve the disc image size.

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
would get rereleased on PSP, with both parts of BTLV being crammed into one UMD.

Note: both [<ins>Double Cast</ins>](https://www.romhacking.net/translations/5777/) and
[<ins>Sampaguita</ins>](https://github.com/Eight-Mansions/yarudora_3_psp) on PSP have
English fan translation patches. I learned of this after I was done playing
Double Cast PS1. I think, had I known about the patches before buying my copies,
I still would have gotten the much more affordable PS1 releases (~$15 each vs
~$100 each on eBay).

I own copies of Double Cast PS1 (100.00%), Kisetsu o Dakishimete PS1 (~96%, all
endings viewed), Sampaguita PS1 (100.00%), Scandal (barely started), and Blood
The Last Vampire PSP (not started).

### Hacking progress
I started with digging around in Double Cast because I finished it first, but
also looked in Kisetsu once I had most of the endings.

In light of how Cargodin, the translator for the aforementioned PSP patches, has
said a similar project for Yukiwari no Hana has stalled but has a complete story
translation ([<ins>source</ins>](https://www.romhacking.net/forum/index.php?msg=325961)),
I think I would like to focus on looking at Kisetsu o Dakishimete.

I determined the text encoding and found which files contain the scenario text.
This was enough information for me to make a basic text dumper, for just the
text without the pointers. More on the pointers later.

I confirmed two suspicions of mine that Sugar & Rockets reused file formats and
code between the games (Sony published all four in 1998), and that the script
file dumper I wrote for Double Cast also works for Kisetsu and Sampaguita. It
should be safe to say it'll work for Yukiwari no Hana as well.

I was able to intuit the text pointers' format (16-bit intra-file offsets).
They exist within part of the text files that I think is "scripting data,"
separate from the text. Ideally, I would replicate the game's "parse scripting
data" code in the dumper to, for example, allow for more text boxes between
changing graphics, or to give more fine control over how the game syncs up text,
graphics, FMVs, etc. However, Ghidra revealed that the format is much more
complicated than I thought it would be. As a stopgap, my dumper currently gets
all start offsets of strings, collects possible text pointer values from the
scripting data, and cross references these two data sets. I would imagine there
must be pointers for the scripting data as well (do choices, jump to scripting
data based on progress flags, etc.), but I have not looked into this yet.

One complication for rebuilding the disc images: they use an unusual layout for
the voice acting's audio files. I found *a* way to perfectly rebuild the discs
from their extracted file systems: hard-coding the start sectors of all the XA
files (you cannot just write a file to the sector after the end of the previous
file). Hard-coded start sectors are fine for a quick rebuild test but will wreak
havoc once you want to insert translated script files that most likely will not
fit in the original script files' space. Perhaps, this is a reason as to why the
existing patches of Double Cast and Sampaguita are for the PSP releases.

## Kamaitachi no Yoru Tokubetsu-hen (PS1)
This is totally different internally compared to Otogirisou PS1 and Machi PS1.
Some of the script files are compressed. Ghidra's decompilation of the relevant
decompression ASM was really long and complicated, and so I decided to put that
off for another day.

## Mr. Driller A (GBA)
This has my favorite version of the series's Dristone mode. I've identified a
decent amount of the text but haven't gotten around to making text dumpers.

## Magic Knight Rayearth 2nd: The Missing Colors (GB)
I had played this in Japanese and like this the best of the Rayearth games
besides the one on Saturn. It's still a bit simplistic for a JRPG, though. I was
disappointed to find that the script in the existing translation patch had to be
greatly compromised to fit, because the patch creator couldn't repoint the text.

I dug around in this and found a decent amount of text in it, but I won't be too
upset if another group has/had made more significant progress in it than me.
