Typography
==========

* [User Interface Typography](https://imperavi.com/books/ui-typography/)
    * > This book is about how to do good user interface typography, from basic things and principles to building layout and various design elements. The book has hundreds of illustrations that explain every nuance and principle. 
* [The Elements of Typographic Style Applied to the Web](http://webtypography.net/)
    * > For too long typographic style and its accompanying attention to detail have been overlooked by website designers, particularly in body copy. In years gone by this could have been put down to the technology, but now the web has caught up. The advent of much improved browsers, text rendering and high resolution screens, combine to negate technology as an excuse.
* [Font size is useless; let’s fix it](https://tonsky.me/blog/font-size/)
* [Please Stop Using Grey Text](https://tangledweb.xyz/please-stop-using-grey-text-3d3e71acfca8)
* Concept
    * [Continuous Typography](https://maxkoehler.com/posts/continuous-typography/) - Notes toward a continuous framework for screen typography
        * Typography on the web is differnt to paper. We make lots of decisions about fonts. We could have functions to select these

* [Bunny Fonts](https://fonts.bunny.net/about)
    * GDPR open drop in replacement for google fonts
* [Drawing with Zero Width Characters](https://zw.swerdlow.dev/)
    * Arabic characters used in the Qur'an, referred to as Tajweed marks - stack upwards and downwards
    * Not clipped by a bounding box - they break out of text space on a webpage. AMAZING!
* [The Legibility of Serif and Sans Serif Typefaces](https://library.oapen.org//handle/20.500.12657/53344) 2022 Book (Free)
    * > legibility of different kinds of typefaces, which goes back over 140 years in the case of reading from paper and more than 50 years in the case of reading from screens.

### Fonts for coding

* [Input - Fonts for code](https://input.djr.com/preview/)
    * Live preview of coding font - LOADS of cool options - great for exploring typography
* [CodingFont](https://www.codingfont.com/)
    * Asks you to compare two fonts and helps you find your _perfect_ coding font
    * Mine was `Inconsolata`
* [programmingfonts.org](https://www.programmingfonts.org/)
    * fonts for coding with previews


Fonts
-----

* Raster Fonts
    * Mario's Lab [Rendering like it's 1996 - Bitmap fonts and DOS](https://marioslab.io/posts/rendering-like-its-1996/dos-nostalgia/)
        * Testing graphics throughput on a 486 (touch video memory ONCE as you have limited bandwidth)
    * [Arcade Game Typography](https://readonlymemory.vg/shop/book/arcade-game-typography/)
    * [ZX Origins](https://damieng.com/typography/zx-origins) - 8x8 mono bitmap fonts
    * [5x5 Pixel font for tiny screens](https://maurycyz.com/projects/mcufont/)
        * Comparison of other smaller fonts
    * [Tiny bitfield based text renderer](https://www.onirom.fr/wiki/blog/25-09-2022_tiny_bitfield_based_text_renderer/)
        * Tiny nanofont3x4 - the samllest typeface with upper and lowercase latters
        * Anders de Flon created a 3x3 font but it is upper case only.
        * [dotsies](https://dotsies.org/) a 1x5 font to replace glyphs!
        * [twoslice](https://joefatula.com/twoslice.html) a 2px tall font that is 'somewhat'(?) readable
    * [NFG's Arcade Font Engine](https://nfggames.com/games/fontmaker/lister.php)
        * https://github.com/calaldees/TeachProgramming/blob/12614dd3905ea15d45d1ce9d7cf58f5423a29b2d/teachprogramming/static/projects/game/pygame_zoomer.py#L100
        * ```python
            def font_loader(filename, sequence='ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789', size=8, font_name='aof2'):
                """
                Load fonts for use with PyGame
                https://nfggames.com/games/fontmaker/index.php
                https://nfggames.com/system/arcade/arcade.php/y-pabom/z-0/x-ABCDEFGHIJKLMNOPQRSTUVWXYZ01234567890
                """
                filename = Path(filename)
                # Download font if it does not exist
                if not filename.exists():
                    filename.parent.mkdir(parents=True, exist_ok=True)
                    url = f'https://nfggames.com/system/arcade/arcade.php/y-{font_name}/z-{(size/8)-1}/x-{sequence}'
                    with urllib.request.urlopen(url) as url_request, filename.open(mode='wb') as filehandle:
                        filehandle.write(url_request.read())
                # Load font to dict
                image = pygame.image.load(str(filename))
                return MappingProxyType({
                    character: image.subsurface((i*size, 0, size, size))
                    for i, character in enumerate(sequence)
                })
          ```
        * TODO: Add support for wraparound black and white fonts. See TeachProgramming enhancement
    * [BitmapFonts](https://github.com/ianhan/BitmapFonts/blob/main/README.md)
        * My collection of bitmap fonts pulled from various demoscene archives over the years
    * [hoard-of-bitfonts](https://github.com/robhagemans/hoard-of-bitfonts/)
        * Black and white fonts in text files for retro computers
    * [Raster CRT Typography (According to DEC)](https://www.masswerk.at/nowgobang/2019/dec-crt-typography)
        * html5 canvas simulator for raster fonts on CRT
    * [opengameart.org pixel font pack](https://opengameart.org/content/bitmap-font-pack)
    * [Game Font Forensics](https://int10h.org/blog/2024/02/game-font-forensics/)
        * Comparing fonts on the Apple2 and IBM-PC
        * [IBM VGA 8x16](https://int10h.org/oldschool-pc-fonts/fontlist/font?ibm_vga_8x16#-)
* Bitmap Fonts
    * [Bitmap fonts—a technology overview](https://home.octetfont.com/blog/2026-07-02/bitmap-fonts.html)
    * Old 8x8 fonts have
        * > no concept of strikes, name, encodings, fancy typography, or anything like that. Just a bunch of bytes in ROM
    * So how do we do italics and bold with bitmaps?! Wow!
    * [A few interesting modern pixel fonts](https://unsung.aresluna.org/a-few-interesting-modern-pixel-fonts/)
        * [ANALOG MONO](https://gleeson.itch.io/analog-mono)
            * Recommended Font Size: 20px
    * [bitmapped_vs_vector_fonts.md](https://gist.github.com/abainbridge/a4b2647ea91e661a7576417bd98f1695)
        * bitmaps have no aliasing and are just sharper
* TrueType (only black and white flat)
    * Rendering
        * [Writing a TrueType font renderer](https://axleos.com/writing-a-truetype-font-renderer/)
            * Amazing breakdown of the process and querks
    * Fonts
        * [Lexend](https://www.lexend.com/)
            * [github](https://github.com/ThomasJockin/lexend)
            * See [[Accessibility]]
        * [evangelion](https://fontsinuse.com/uses/28760/neon-genesis-evangelion)
        * [Helvetica: feature-length documentary](https://www.hustwit.com/helvetica)
        * [Inter](https://rsms.me/inter/) - Inter is a typeface carefully crafted & designed for computer screens
        * [gamefontlibrary.com](https://www.gamefontlibrary.com/) - Fonts used in modern games
* Uniwidth/Multiplex/Duplexed/Equal-width
    * [Uniwidth typefaces for interface design](https://uxdesign.cc/uniwidth-typefaces-for-interface-design-b6e8078dc0f7)
* Monospace
    * [OpenMono](https://openmono.com/)
    * [Intel One Mono](https://github.com/intel/intel-one-mono)
    * [Nordwand-Mono](https://github.com/tywr/Nordwand-Mono)
    * [the-monospace-web](https://owickstrom.github.io/the-monospace-web/)
        * Using fixed with fonts for layout - web - from markdown
    * [Coding with Character](https://realdougwilson.com/writing/coding-with-character)
        * Monospace fonts for coding with personality
        * If you spend all day looking at code, letters, and characters—why not make it fun?
    * [Dev Fonts](https://devfonts.gafi.dev/) - free monospace font comparison
    * [Myna](https://github.com/sayyadirfanali/Myna?tab=readme-ov-file) - monospace typeface designed for symbol-rich programming 
    * [comic-mono](https://dtinth.github.io/comic-mono-font/)
    * [Typography in 8 bits: System fonts](https://damieng.com/blog/2011/02/20/typography-in-8-bits-system-fonts/)
        * Spectrum, c64, amstrad, apple2, atari 400/800, bbc, msx
    * [oldschool-pc-fonts](https://int10h.org/oldschool-pc-fonts/readme/)
        * [fontlist](https://int10h.org/oldschool-pc-fonts/fontlist/)
        * [romfont](https://github.com/spacerace/romfont)
        * [ibm-prototype](https://int10h.org/blog/2016/03/olympiad-ibm-prototype-fonts-unearthed/)
    * [rewtnull/amigafonts](https://github.com/rewtnull/amigafonts) - Faithfully remade multi platform Amiga fonts in Amiga aspect
    * [Old Timey Mono (Typewriter)](https://github.com/dse/old-timey-mono-font)
* Custom
    * [Making a font](https://kokorobot.ca/site/making_a_font.html)
        * for comicbooks
    * Handwriting
        * [font based on my handwriting](https://sachachua.com/blog/2020/06/pythonfontforgeorg-i-made-a-font-based-on-my-handwriting/)
        * [Coding my Handwriting](https://www.amygoodchild.com/blog/cursive-handwriting-in-javascript)
    * [Creating a handwritten TrueType font in Linux](https://gordonlesti.com/creating-a-handwritten-truetype-font-in-linux/)
        * example and instructions
        * > I always wanted to create a font out of my handwritten letters and in this small tutorial I will show you the way I have done it with the help of FontForge, Inkscape and GIMP.
    * [calligrapher.ai](https://www.calligrapher.ai/)
        * AI generated handwriting
    * [bastardica](https://bastardica.mitpit.com/)
        * Troll font - make fonts amalgamated from other fonts
        * Fonts have dynamic processing properties passed to them!!!
    * [A font that reads what you wrote](https://rohanadwankar.github.io/posts/semfont.html)
        * > semfont is a small library that sets typography automatically. As you can see below it automatically highlights, colors, bolds, and italicizes text which aims to make it easier to read.
* Exotic
    * [Nabla: Isometric font](https://nabla.typearture.com/)
    * [Teranoptia](https://www.tunera.xyz/fonts/teranoptia/)
        * build monsters with fonts (no letters, just using font as a glyph)
    * [Libre Barcode Project](https://graphicore.github.io/librebarcode/)
        * Font for `Code 39`, `Code 128`, and `EAN/UPC` barcodes from text
* Color fonts
    * [Google Color Fonts](https://fonts.google.com/knowledge/introducing_type/introducing_color_fonts)
* [Variable Fonts](https://v-fonts.com/)
    * Fonts with variables!
    *  v0.2 A simple resource for finding and trying variable fonts 
* [](https://x.com/poetengineer__/status/1887601659980767275)
    * > at its core, the project plays around with 2 ideas:
       > 1. categorical sameness: how a single letter stays recognizable across different typefaces
       > 2. stylistic sameness: how different letters from one typeface maintain a coherent aesthetic
    * [Hofstadter and McGraw (1993) - Letter Spirit - An Emergent Model of The Perception and Creation of Alphabetic Style](https://www.scribd.com/document/406872126/Hofstadter-and-McGraw-1993-Letter-Spirit-An-Emergent-Model-of-the-Perception-and-Creation-of-Alphabetic-Style)
* Animated Fonts
    * [Introducing Kermit: A typeface for kids](https://microsoft.design/articles/introducing-kermit-a-typeface-for-kids/)
        * Using design to empower children by making reading easier, improving comprehension, and helping dyslexics.
* AI Resistant fonts!
    * [decoy-font](https://www.mixfont.com/experiments/decoy-font)


Security with fonts
-------------------

* [Fonts are still a Helvetica of a Problem](https://www.canva.dev/blog/engineering/fonts-are-still-a-helvetica-of-a-problem/) - CVEs in three strange places and the unique problem of safely processing and handling fonts.
    * Lots of formats - lots of attack area - examples of POC of [[security]] vulnerabilities
    * Postscript, OpenType, TrueType, SVG. So many formats

Font editors
------------
* [FontForge](https://www.online-tech-tips.com/how-to-create-your-own-fonts-and-edit-truetype-fonts/)
    * Bitmaps to fonts?
* [FontLab](https://www.fontlab.com/font-editor/bitfonter/)
    * A $999 service for fonts?


Font Use
========

* [The Best Google Font Pairings for 2025](https://www.leadpages.com/blog/best-google-fonts)
* [ Fonts in Use ](https://fontsinuse.com/)
    * An independent archive of typography.

Physical Typography
===================

* [Remnants of a Legendary Typeface Have Been Rescued From the River Thames](https://news.artnet.com/art-world/doves-typeface-2454807)
    * Doves Type was thrown into the water a century ago, following a dispute between its creators.
    * (amazing story of recovering lead type from the Thames. Mudlarks are professionals who recover historical items from rivers. got port of london authority)


Purchasing Typography
=====================

* [Typeface licenses](https://davesmyth.com/typeface-licenses)


[Accessibility]: accessibility.md "Accessibility"
[security]: security.md "Hacking and Security"

