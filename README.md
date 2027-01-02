# Awesome Typography with stars

Curated list about digital typography.

## Contents

* [Specifications](#specifications)
* [OpenType](#opentype)
* [Assembly](#assembly)
* [Shell](#shell)
* [C](#c)
* [C++](#c-1)
* [C#](#c-2)
* [Rust](#rust)
* [OCaml](#ocaml)
* [JavaScript](#javascript)
* [Python](#python)
* [Java](#java)
* [Ruby](#ruby)
* [Go](#go)
* [PHP](#php)
* [Perl](#perl)
* [Processing](#processing)
* [Clojure](#clojure)
* [UFO](#ufo)
* [Tools with GUI](#tools-with-gui)
* [Font Validator](#font-validator)
* [Font Testing Websites](#font-testing-websites)
* [Miscellaneous](#miscellaneous)
* [Fonts](#fonts)
* [TrueType](#truetype)
* [Publications](#publications)
* [Videos](#videos)
* [Contribute](#contribute)

## Specifications

* [Boring Expansion](https://github.com/harfbuzz/boring-expansion-spec) ⭐ 94 | 🐛 74 | 📅 2026-12-26 - Font format proposals for larger glyph sets, cubic outlines, variable components, and enhanced variation mapping.
* [the-cff-table](https://github.com/Pomax/the-cff-table) ⭐ 19 | 🐛 1 | 📅 2018-04-03 - Markdown conversion of the Adobe Tech notes 5176 and 5177 about CFF.
* [Microsoft's Documentation](https://docs.microsoft.com/en-us/typography/opentype/spec/)
* [Apple's Documentation](https://developer.apple.com/fonts/TrueType-Reference-Manual/)
* [The Compact Font Format
  Specification](https://adobe-type-tools.github.io/font-tech-notes/pdfs/5176.CFF.pdf) - Technical Note #5176.
* [Adobe's Documentation](https://www.adobe.com/devnet/font.html)
* [Unicode CLDR Exemplar Characters](https://www.unicode.org/cldr/charts/latest/by_type/core_data.alphabetic_information.main.html) - Compare locale-specific letter sets and browse related punctuation and numbering charts when planning font coverage.
* [W3C Language Enablement Index](https://www.w3.org/International/typography/) - Find script-specific layout requirements, tests, and browser support gaps for web typography.

## OpenType

* [OpenType: let's learn how modern fonts actually work](https://pomax.github.io/#gh-weblog-1449777175633)
* [The OpenType Cookbook](http://opentypecookbook.com) - Introduction to OpenType features for type designers. [(Source)](https://github.com/typesupply/opentype-feature-intro) ⭐ 123 | 🐛 18 | 📅 2024-02-05.
* [A bit of font generation](https://pomax.github.io/CFF-glyphlet-fonts/) - Brief excursion into OpenType.
* [OpenType Language System Tags](https://learn.microsoft.com/en-us/typography/opentype/spec/languagetags) - Look up registered tags for language-specific OpenType layout, including localized glyph forms.

## Assembly

* [amigafonts](https://github.com/rewtnull/amigafonts) ⭐ 386 | 🐛 3 | 📅 2020-02-05 - Faithfully remade multi platform Amiga fonts in Amiga aspect.
* [Fontraption](https://github.com/viler-int10h/Fontraption) ⭐ 125 | 🐛 4 | 🌐 Assembly | 📅 2024-09-07 - A tiny but powerful VGA text mode font editor for DOS.
* [gb-vwf](https://github.com/ISSOtm/gb-vwf) ⚠️ Archived - A very powerful Variable-Width Font engine for the Game Boy & Game Boy Color.
* [protracker-font](https://github.com/echolevel/protracker-font) ⭐ 33 | 🐛 0 | 📅 2017-05-22 - 8x8 pixel font reconstructed as TTF from the Protracker v2.3D/v2.3E assembly source.
* [CGA-font-compare](https://github.com/viler-int10h/CGA-font-compare) ⭐ 9 | 🐛 0 | 🌐 Assembly | 📅 2022-11-18 - DOS tool to check if your CGA card uses the same ROM font as the original IBM CGA.
* [x86-Assembly-Font-Renderer](https://github.com/mchlmmc/x86-Assembly-Font-Renderer) ⭐ 6 | 🐛 0 | 🌐 Assembly | 📅 2018-06-12 - Bootloader that draws characters from a 5x7px font.
* [Atari-Font-To-Code](https://github.com/kenjennings/Atari-Font-To-Code) ⭐ 5 | 🐛 0 | 🌐 C | 📅 2017-08-26 - An over-engineered Linux tool to convert an Atari 8-bit font to BASIC, C, and Assembly source.
* [x86-Assembly-Fonts](https://github.com/ArTicZera/x86-Assembly-Fonts) ⭐ 2 | 🐛 0 | 🌐 Assembly | 📅 2024-03-22 - Use different bitmap fonts in your Real Mode OS using bitmaps and pixel routines.
* [xfnt](https://github.com/hexagonix/xfnt) ⭐ 2 | 🐛 0 | 🌐 Assembly | 📅 2026-08-16 - Fontes gráficas para Hexagon/Hexagon graphic fonts.
* [Atari-Binary-To-Code](https://github.com/kenjennings/Atari-Binary-To-Code) ⭐ 1 | 🐛 0 | 🌐 C | 📅 2017-10-31 - Over-engineered Linux utility to output binary data as text source for Atari 8-bit BASIC, 6502 Assembly, C, or text.
* [persian-assembly-font](https://github.com/imnr/persian-assembly-font) ⭐ 1 | 🐛 0 | 🌐 Assembly | 📅 2019-06-22 -  Design and implementation of Persian alphabet letters in Assembly.
* [again](https://github.com/samoylenko/again) ⚠️ Archived - My custom DirectX/Assembly/Raster-font PC Intro engine (2005).
* [Atari font as assembly source](https://forums.atariage.com/topic/267380-atari-font-as-assembly-source-file)
* [cracker](https://codefloe.com/shred/cracker) - Text, graphics and font ripper for the ZX Spectrum.
* [font-topaz-ng](https://codeberg.org/ideasman42/font-topaz-ng) - Amiga's system font, vectorized for modern systems.

## Shell

* [fontpreview-tui](https://codeberg.org/DCoderUltra/fontpreview-tui) - Minimal command line tool that allows to visualize fonts inside the terminal and copy the selected font to the clipboard.
* [NerdFetch](https://codeberg.org/ThatOneCalculator/NerdFetch) - A POSIX \*nix (Linux, macOS, Android, BSD, etc) fetch script using Nerdfonts (and others).

## C

* [stb\_truetype](https://github.com/nothings/stb/) ⭐ 35,332 | 🐛 31 | 🌐 C | 📅 2026-12-20 - Parse, decode, and rasterize characters for TrueType fonts. Single header file.
* [sway](https://codeberg.org/dnkl/sway) - This is a fork of <https://github.com/swaywm/sway> ⭐ 17,669 | 🐛 1,567 | 🌐 C | 📅 2026-12-28 that replaces pango with <https://codeberg.org/dnkl/fcft> for font rendering.
* [freetype-gl](https://github.com/rougier/freetype-gl) ⭐ 1,749 | 🐛 76 | 🌐 C | 📅 2026-07-20 - OpenGL text using one vertex buffer, one texture and FreeType.
* [Slug](https://github.com/EricLengyel/Slug) ⭐ 1,616 | 🐛 0 | 🌐 HLSL | 📅 2026-12-07 - Reference code for the Slug Algorithm.
* [AFDKO](https://github.com/adobe-type-tools/afdko) ⭐ 1,196 | 🐛 219 | 🌐 PostScript | 📅 2026-11-23 - Adobe Font Development Kit for OpenType. See [AFDKO Overview](https://adobe-type-tools.github.io/afdko/AFDKO-Overview.html).
* [otfcc](https://github.com/caryll/otfcc) ⚠️ Archived - Parses & writes SFNT structures.
* [picasso](https://github.com/onecoolx/picasso) ⭐ 381 | 🐛 0 | 🌐 C++ | 📅 2026-07-21 - High quality 2D vector graphic rendering library. It support path , matrix , gradient , pattern , image and truetype font.
* [Raqm](https://github.com/HOST-Oman/libraqm) ⭐ 342 | 🐛 7 | 🌐 C | 📅 2026-07-23 - Library for complex text layout.
* [slughorn](https://github.com/AlphaPixel/slughorn) ⭐ 341 | 🐛 2 | 🌐 C++ | 📅 2026-12-18 - Library for shoehorning the Slug text/graphics GPU rendering library into projects.
* [SheenBidi](https://github.com/mta452/SheenBidi) ⭐ 236 | 🐛 5 | 🌐 C | 📅 2026-12-26 - World's most sophisticated implementation of latest unicode bidirectional algorithm.
* [ttf2mesh](https://github.com/fetisov/ttf2mesh) ⭐ 236 | 🐛 12 | 🌐 C++ | 📅 2024-06-26 - Standalone library for TrueType font tessellation. Allows to load ttf-file and convert its glyphs to 2D or 3D mesh objects without rasterization.
* [Sluggish](https://github.com/mightycow/Sluggish) ⭐ 207 | 🐛 0 | 🌐 C | 📅 2026-03-17 - Toy CPU and GPU implementations of the Slug rendering algorithm.
* [sfntly](https://github.com/rillig/sfntly) ⭐ 178 | 🐛 6 | 🌐 Java | 📅 2022-01-27 - A Library for Using, Editing, and Creating SFNT-based Fonts.
* [hamza](https://github.com/saidwho12/hamza) ⭐ 59 | 🐛 4 | 🌐 C | 📅 2025-03-13 - C Unicode/OpenType Library.
* [RREFont](https://github.com/cbm80amiga/RREFont) ⭐ 49 | 🐛 1 | 🌐 C | 📅 2024-09-19 - Fast RRE Font rendering library.
* [SheenFigure](https://github.com/mta452/SheenFigure) ⭐ 34 | 🐛 4 | 🌐 C | 📅 2023-11-17 - Implementation of advanced typographic tables of OpenType specification.
* [WOFF](https://github.com/samboy/WOFF) ⭐ 24 | 🐛 0 | 🌐 C | 📅 2019-02-24 - Conversion reference code.
* [osgSlug](https://github.com/AlphaPixel/osgSlug) ⭐ 18 | 🐛 1 | 🌐 C++ | 📅 2026-12-05 - Slug support for OpenSceneGraph via SlugHorn.
* [ttf](https://github.com/michaelrsweet/ttf) ⭐ 15 | 🐛 2 | 🌐 C | 📅 2027-01-01 - TrueType/OpenType Font Library.
* [craftmicro-fonts](https://github.com/craftmicro/craftmicro-fonts) ⭐ 3 | 🐛 2 | 🌐 C | 📅 2024-08-16 - Pixel/bitmap font library for Craft Micro SDK.
* [libint10h\_fonts](https://github.com/cellularmitosis/libint10h_fonts) ⭐ 2 | 🐛 0 | 🌐 C | 📅 2024-06-26 - The int10h.org bitmap font collection as a library of C structs.
* [TeensieFont](https://github.com/roundsToThree/TeensieFont) ⭐ 1 | 🐛 0 | 🌐 C | 📅 2024-09-04 - A tiny font library intended for use on Arduino and other similar platforms.
* [FreeType](https://www.freetype.org) - Freely available software library to render fonts.
* [QuesoGLC](https://sourceforge.net/projects/quesoglc) - Free implementation of the OpenGL Character Renderer.
* [fcft](https://codeberg.org/dnkl/fcft) - A simple library for font loading and glyph rasterization using FontConfig, FreeType and pixman.
* [mcufont](https://github.com/mcufont) - A font rendering library for microcontrollers.
* [libparsesfnt](https://codeberg.org/maandree/libparsesfnt) - SFNT parsing library.
* [libparsepsf](https://codeberg.org/maandree/libparsepsf) - PC Screen Font parsing library.
* [libparsepcf](https://codeberg.org/maandree/libparsepcf) - Portable Compiled (font) Format parsing library.
* [libtracebitmap](https://codeberg.org/maandree/libtracebitmap) - Bitmap tracing library.
* [libglitter](https://codeberg.org/maandree/libglitter) - Subpixel-rendering library.
* [libfonts](https://codeberg.org/maandree/libfonts) - Library for font listing, searching, and configurations.
* [otf2ttf](https://codeberg.org/zzkt/otf2ttf) - Convert an OTF font to TTF.
* [psftools](https://codeberg.org/gnarz/psftools) - A simple textfile based psf font editor suite.
* [font-config-info](https://codeberg.org/derat/font-config-info) - Print Linux font configuration.
* [Fontconfig](https://gitlab.freedesktop.org/fontconfig/fontconfig) - Library for font discovery, configuration, and matching.

## C++

* [HarfBuzz](https://github.com/harfbuzz/harfbuzz) ⭐ 6,350 | 🐛 93 | 🌐 C++ | 📅 2027-01-02 - OpenType text shaping engine.
* [msdfgen](https://github.com/Chlumsky/msdfgen) ⭐ 4,991 | 🐛 8 | 🌐 C++ | 📅 2026-12-24 - Generate multi-channel signed distance fields from font glyphs for scalable text rendering in real-time graphics.
* [WOFF2](https://github.com/google/woff2) ⭐ 1,834 | 🐛 99 | 🌐 C++ | 📅 2026-12-17 - Reference implementation for WOFF2 font compression and decompression.
* [FontView](https://github.com/googlei18n/fontview) ⚠️ Archived - Demo app that displays fonts with a free/libre/open-source text rendering stack: FreeType, HarfBuzz and Raqm.
* [font to svg](https://github.com/donbright/font_to_svg) ⭐ 271 | 🐛 2 | 🌐 C++ | 📅 2022-11-21 - Render characters from font files into an SVG path.
* [Text rendering tests](https://github.com/unicode-org/text-rendering-tests) ⭐ 189 | 🐛 19 | 🌐 HTML | 📅 2026-08-24 - Test suite for text rendering.
* [LCDF Typetools](https://github.com/kohler/lcdf-typetools) ⭐ 172 | 🐛 5 | 🌐 C++ | 📅 2025-05-08 - Utilities for manipulating OpenType, PostScript Type 1, and Multiple Master fonts.
* [FTGLES](https://github.com/cdave1/ftgles) ⭐ 144 | 🐛 10 | 🌐 C++ | 📅 2018-02-28 - TrueType font rendering library for OpenGL ES on iOS devices (iPad and iPhone).
* [ascii-art](https://github.com/codewithnick/ascii-art) ⭐ 98 | 🐛 24 | 🌐 C++ | 📅 2025-01-29 - A C++ library to make everyday alphabets look much better on the terminal , this project uses OOPS concepts to make unique fonts and display letters on command line.
* [stb-truetype-opengl-examples](https://github.com/0xc0dec/demos) ⭐ 48 | 🐛 0 | 🌐 C++ | 📅 2026-03-31 - Examples of TrueType font rendering in C++11 using stb\_truetype library and OpenGL 3+.
* [trex](https://github.com/KyrietS/trex) ⭐ 40 | 🐛 3 | 🌐 C++ | 📅 2025-07-27 - Font rendering, atlas generation and text shaping library written in C++.
* [artery-font-format](https://github.com/Chlumsky/artery-font-format) ⭐ 38 | 🐛 1 | 🌐 C++ | 📅 2026-12-15 - Artery Atlas Font format library.
* [DigiFont](https://github.com/cbm80amiga/DigiFont) ⭐ 31 | 🐛 0 | 🌐 C++ | 📅 2024-09-09 - Library for nice, scalable digit rendering using any Arduino GFX libraries.
* [TTFPatch](https://github.com/rmuch/ttfpatch) ⭐ 28 | 🐛 2 | 🌐 C++ | 📅 2014-07-12 - Mirror of TTFPATCH by Wolfram Esser, modified to support fonts conforming to newer OTF specifications, built for modern versions of Windows.
* [vectorfontstorm](https://github.com/VoxelStorm-Ltd/vectorfontstorm) ⭐ 2 | 🐛 0 | 🌐 C++ | 📅 2026-09-14 - C++ vector font rendering library for OpenGL 3D text rendering, by VoxelStorm Resources.
* [Slug library](https://sluglibrary.com/) - Dynamic GPU Font Rendering and Advanced Text Layout (Minimum $1500 for a license and access to the source code, a demo is available, only for Windows).
* [bmfont](https://sourceforge.net/projects/bmfont) - Bitmap font generator.
* [psfmaker](https://codeberg.org/CodePoet2005/psfmaker) - Tool for making Linux console fonts. Output psf files and c header files.
* [gpu-font-rendering](https://codeberg.org/daynyte/gpu-font-rendering) - GPU font rendering from vector outlines demonstration.
* [font](https://codeberg.org/daynyte/font) - FreeType/HarfBuzz Node for Elixir.
* [scalable-font2](https://codeberg.org/bzt/scalable-font2) - Scalable Screen Font 2.0 renderer and file format specification.
* [ICU](https://unicode-org.github.io/icu/userguide/) - Unicode and internationalization libraries with support for text boundaries, bidirectional text, and normalization.

## C\#

* [Typography](https://github.com/LayoutFarm/Typography) ⭐ 460 | 🐛 35 | 🌐 C# | 📅 2023-09-18 - C# Font Reader (TrueType / OpenType / OpenFont), Glyphs Layout and Rendering.
* [SixLabors.Fonts](https://github.com/SixLabors/Fonts) ⭐ 354 | 🐛 0 | 🌐 C# | 📅 2026-12-20 - Font loading and drawing library.
* [SharpFont](https://github.com/MikePopoloski/SharpFont) ⚠️ Archived - Pure managed TTF / OTF reader and renderer.
* [NRasterizer](https://github.com/vidstige/NRasterizer) ⭐ 41 | 🐛 7 | 🌐 C# | 📅 2018-02-14 - Simple and clean TrueType font renderer written purely in c#.

## Rust

* [cosmic-text](https://github.com/pop-os/cosmic-text) ⭐ 2,220 | 🐛 146 | 🌐 Rust | 📅 2026-12-15 - Text shaping, font fallback, layout, and rendering in Rust.
* [Fontations](https://github.com/googlefonts/fontations) ⭐ 884 | 🐛 313 | 🌐 Rust | 📅 2027-01-01 - Collection of Rust libraries for reading and writing font files.
* [font-kit](https://github.com/servo/font-kit) ⭐ 849 | 🐛 60 | 🌐 Rust | 📅 2026-11-01 - A cross-platform font loading library.
* [font-rs](https://github.com/google/font-rs) ⭐ 773 | 🐛 13 | 🌐 Rust | 📅 2020-09-05 - The fastest font renderer in the world.
* [RustType](https://github.com/redox-os/rusttype) ⭐ 640 | 🐛 7 | 🌐 Rust | 📅 2024-02-07 - Pure Rust alternative to libraries like FreeType.
* [HarfRust](https://github.com/harfbuzz/harfrust) ⭐ 365 | 🐛 22 | 🌐 Rust | 📅 2027-01-02 - Rust port of the HarfBuzz text shaping engine, using Fontations for font parsing.
* [fontc](https://github.com/googlefonts/fontc) ⭐ 198 | 🐛 179 | 🌐 Rust | 📅 2027-01-01 - Compile Glyphs, Designspace, and Fontra font sources into font binaries.
* [Pathfinder](https://github.com/pcwalton/pathfinder) ⭐ 133 | 🐛 0 | 📅 2020-07-29 - Fast, practical GPU rasterizer for OpenType fonts.
* [freetype-rs](https://github.com/PistonDevelopers/freetype-rs) ⭐ 97 | 🐛 27 | 🌐 Rust | 📅 2026-12-30 - Rust bindings for FreeType library.
* [Font toolbox](https://github.com/bodoni/font) ⭐ 41 | 🐛 2 | 🌐 Rust | 📅 2026-12-16 - Rust library for building and parsing fonts.
* [Parser for OpenType fonts](https://github.com/bodoni/opentype) ⭐ 41 | 🐛 1 | 🌐 Rust | 📅 2026-12-25
* [freetype-sys](https://github.com/PistonDevelopers/freetype-sys) ⭐ 34 | 🐛 9 | 🌐 C | 📅 2026-12-30 - Low level bindings for the FreeType font library.
* [MFEKstroke](https://github.com/MFEK/stroke) ⭐ 29 | 🐛 5 | 🌐 Rust | 📅 2023-10-02 - Utilities for stroking paths in UFO glyphs, written in Rust.
* [truetype](https://github.com/PistonDevelopers/truetype) ⭐ 17 | 🐛 6 | 🌐 Rust | 📅 2016-01-27 - Library for reading fonts from the TrueType format.
* [Parser for PostScript fonts](https://github.com/bodoni/postscript) ⭐ 12 | 🐛 0 | 🌐 Rust | 📅 2026-12-16
* [Parser for TrueType fonts](https://github.com/bodoni/truetype) ⭐ 12 | 🐛 0 | 🌐 Rust | 📅 2026-12-12
* [glifparser](https://github.com/MFEK/glifparser.rlib) ⭐ 8 | 🐛 8 | 🌐 Rust | 📅 2024-03-20 - Parser and writer for UFO `.glif` files.
* [glifrenderer](https://github.com/MFEK/glifrenderer.rlib) ⭐ 1 | 🐛 2 | 🌐 Rust | 📅 2024-03-26 - Skia renderer for MFEK glyphs, used by MFEKglif and MFEKufo.
* [font-generator](https://codeberg.org/dullbananas/font-generator) - A genetic algorithm for fonts.
* [bdfreader](https://codeberg.org/heu/bdf-reader) - BDF font format reader.

## OCaml

* [font\_awesome\_icons](https://github.com/janestreet/font_awesome_icons) ⭐ 1 | 🐛 0 | 🌐 OCaml | 📅 2026-11-03 - An OCaml library for Font-Awesome SVG icons.

## JavaScript

* [Satori](https://github.com/vercel/satori) ⭐ 14,350 | 🐛 182 | 🌐 TypeScript | 📅 2027-01-02 - Render HTML and CSS layouts, including text and custom fonts, into SVG.
* [Web Font Loader](https://github.com/typekit/webfontloader) ⭐ 9,236 | 🐛 107 | 🌐 JavaScript | 📅 2024-01-04 - Gives you added control when using linked fonts via @font-face.
* [Fontello](https://github.com/fontello/fontello) ⭐ 7,069 | 🐛 70 | 🌐 JavaScript | 📅 2022-12-31 - This tool lets you combine icon webfonts for your own project.
* [Fontsource](https://github.com/fontsource/fontsource) ⭐ 6,393 | 🐛 9 | 🌐 TypeScript | 📅 2027-01-01 - Self-host open-source fonts through npm packages.
* [fontmin](https://github.com/ecomfe/fontmin) ⭐ 6,218 | 🐛 64 | 🌐 JavaScript | 📅 2025-08-13 - Minify font seamlessly.
* [font-spider](https://github.com/aui/font-spider) ⭐ 5,136 | 🐛 81 | 🌐 JavaScript | 📅 2022-12-30 - Smart webfont compression and format conversion tool.
* [OpenType.js](https://github.com/nodebox/opentype.js) ⭐ 5,078 | 🐛 220 | 🌐 JavaScript | 📅 2026-12-21 - Read and write OpenType fonts.
* [Font Face Observer](https://github.com/bramstein/fontfaceobserver) ⚠️ Archived - Font load events, simple, small and efficient [fontfaceobserver.com](https://fontfaceobserver.com).
* [Typeset.js](https://github.com/davidmerfield/Typeset) ⭐ 2,678 | 🐛 20 | 🌐 JavaScript | 📅 2026-12-04 - HTML pre-processor for web typography (hanging punctuation, soft hyphen insertion, optical margin outdents, small-caps conversion and punctuation substitution).
* [GitHub Font Preview](https://github.com/Mottie/GitHub-userscripts/wiki/GitHub-font-preview) ⭐ 2,055 | 🐛 52 | 🌐 JavaScript | 📅 2024-07-07 - Adds a preview for fonts & glyphs on GitHub with OpenType.js.
* [Troika Three Text](https://github.com/protectwise/troika/tree/main/packages/troika-three-text) ⭐ 2,023 | 🐛 97 | 🌐 JavaScript | 📅 2026-11-28 - Render text in Three.js with signed distance fields, kerning, ligatures, bidirectional layout, and font fallback.
* [Capsize](https://github.com/seek-oss/capsize) ⭐ 1,741 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-17 - Size and align text in CSS using font metrics, trimming space above capital letters and below the baseline.
* [fontkit](https://github.com/foliojs/fontkit) ⭐ 1,695 | 🐛 146 | 🌐 JavaScript | 📅 2027-01-02 - Advanced font engine for Node and the browser.
* [Punycode.js](https://github.com/bestiejs/punycode.js) ⭐ 1,694 | 🐛 48 | 🌐 JavaScript | 📅 2024-04-18 - Robust Punycode converter that fully complies to RFC 3492 and RFC 5891.
* [subfont](https://github.com/Munter/subfont) ⭐ 1,638 | 🐛 16 | 🌐 JavaScript | 📅 2026-09-20 - Command line tool to inject Google font subsets used glyphs into your page.
* [node-emoji](https://github.com/omnidan/node-emoji) ⭐ 1,342 | 🐛 20 | 🌐 TypeScript | 📅 2025-02-07 - 😏 simple emoji support for Node.js projects.
* [glyphhanger](https://github.com/filamentgroup/glyphhanger) ⚠️ Archived - Your web font utility belt. It shows what unicode-ranges are used on a web site (optionally for a font-family or for each font-family). It can also subset web fonts.
* [Typeset](https://github.com/bramstein/typeset) ⭐ 1,040 | 🐛 11 | 🌐 JavaScript | 📅 2026-06-20 - TeX line breaking algorithm in JavaScript.
* [Typr.js](https://github.com/photopea/Typr.js) ⭐ 1,006 | 🐛 10 | 🌐 JavaScript | 📅 2025-08-28 - Process fonts in JavaScript.
* [grapheme-splitter](https://github.com/orling/grapheme-splitter) ⭐ 981 | 🐛 10 | 🌐 JavaScript | 📅 2021-02-12 - JavaScipt library that breaks strings into their individual user-perceived characters.
* [localFont](https://github.com/jaicab/localFont) ⭐ 841 | 🐛 2 | 🌐 CSS | 📅 2016-02-19 - Implement localStorage web font caching in seconds.
* [fontplop](https://github.com/matthewgonzalez/fontplop) ⭐ 790 | 🐛 8 | 🌐 TypeScript | 📅 2021-09-22 - Fast, Simple, & Free Open Source Webfont Converter.
* [Hyphenopoly.js](https://github.com/mnater/Hyphenopoly) ⭐ 736 | 🐛 7 | 🌐 TypeScript | 📅 2026-11-21 - JavaScript polyfill for client-side hyphenation.
* [Hyphenator.js](https://github.com/mnater/Hyphenator) ⚠️ Archived - JavaScript that implements client-side hyphenation of HTML-Documents.
* [Plumin.js](https://github.com/byte-foundry/plumin.js) ⭐ 590 | 🐛 12 | 🌐 JavaScript | 📅 2018-04-20 - Create and manipulate fonts in the browser.
* [Hypher](https://github.com/bramstein/hypher) ⭐ 582 | 🐛 6 | 🌐 JavaScript | 📅 2018-07-29 - Fast and small JavaScript hyphenation engine.
* [Brotli.js](https://github.com/foliojs/brotli.js) ⭐ 539 | 🐛 25 | 🌐 JavaScript | 📅 2026-12-12 - A JavaScript port of the Brotli compression algorithm, as used in WOFF2.
* [fonteditor-core](https://github.com/kekee000/fonteditor-core) ⭐ 390 | 🐛 24 | 🌐 JavaScript | 📅 2026-10-05 - Read, write, transform fonts in JavaScript.
* [ttf2woff](https://github.com/fontello/ttf2woff) ⭐ 356 | 🐛 1 | 🌐 JavaScript | 📅 2022-11-23 - Convert TTF to WOFF, for Node.js.
* [ttf2woff2](https://github.com/nfroidure/ttf2woff2/) ⭐ 345 | 🐛 22 | 🌐 C | 📅 2026-05-18 - Convert TTF files to WOFF2.
* [fontblast](https://github.com/eugene1g/font-blast) ⭐ 338 | 🐛 5 | 🌐 JavaScript | 📅 2019-05-07 - Give me an icon-font, and I'll create individual SVG/PNG files for all icons in it.
* [webfont](https://github.com/itgalaxy/webfont) ⭐ 310 | 🐛 44 | 🌐 TypeScript | 📅 2026-12-05 - Awesome generator of webfont, WOFF2, WOFF, EOT, TTF and SVG.
* [harfbuzzjs](https://github.com/harfbuzz/harfbuzzjs) ⭐ 308 | 🐛 11 | 🌐 TypeScript | 📅 2026-12-16 - HarfBuzz text shaping for browser and Node.js projects through WebAssembly.
* [node-unicode-data](https://github.com/mathiasbynens/node-unicode-data) ⭐ 153 | 🐛 13 | 🌐 JavaScript | 📅 2026-12-04 - JavaScript-compatible Unicode data generator.
* [ttf2eot](https://github.com/fontello/ttf2eot) ⭐ 142 | 🐛 0 | 🌐 JavaScript | 📅 2022-02-04 - Convert TTF to EOT for Node.js.
* [variableFont.js](https://github.com/Monotype/variableFont.js) ⭐ 142 | 🐛 2 | 🌐 JavaScript | 📅 2021-05-18 - Handles variable fonts through OpenType.js.
* [fontwr](https://github.com/raphaklaus/fontwr) ⭐ 136 | 🐛 14 | 📅 2020-10-30 - Font manager for web projects.
* [OpenType](https://github.com/bramstein/opentype) ⚠️ Archived - Font parser in JavaScript.
* [custom-fonts-in-emails](https://github.com/ladjs/custom-fonts-in-emails) ⭐ 132 | 🐛 0 | 🌐 JavaScript | 📅 2023-06-20 - Extremely easy way to use custom fonts in emails without having to use art software.
* [opentype-layout](https://github.com/Jam3/opentype-layout) ⭐ 88 | 🐛 2 | 🌐 JavaScript | 📅 2016-06-21 - Experimental word-wrapping and layout for OpenType.js.
* [ChromaCheck](https://github.com/RoelN/ChromaCheck) ⭐ 87 | 🐛 8 | 🌐 JavaScript | 📅 2023-07-08 - Feature test for color font support in browsers.
* [SVG font creator](https://github.com/fontello/svg-font-create) ⭐ 69 | 🐛 1 | 🌐 JavaScript | 📅 2018-02-18 - Create SVG font from separate images.
* [fontfacegen](https://github.com/agentk/fontfacegen) ⭐ 60 | 🐛 13 | 🌐 JavaScript | 📅 2027-01-01 - Browser font-face generator for creating browser usable fonts from TTF's or OTF's.
* [unicode-properties](https://github.com/foliojs/unicode-properties) ⭐ 60 | 🐛 1 | 🌐 JavaScript | 📅 2026-12-03 - Provides fast access to unicode character properties.
* [A-binary-parser-generator](https://github.com/Pomax/A-binary-parser-generator) ⭐ 40 | 🐛 7 | 🌐 JavaScript | 📅 2023-08-19 - This project aims to create a tool that can turn a spec file into a parser skeleton for binary data files such as OpenType fonts, PNG images, etc.
* [cubic2quad](https://github.com/fontello/cubic2quad) ⭐ 36 | 🐛 0 | 🌐 JavaScript | 📅 2026-08-26 - Approximates cubic bezier curves with quadratic ones.
* [Open Type playground](https://github.com/magalhini/open-type-playground) ⭐ 35 | 🐛 0 | 🌐 HTML | 📅 2016-04-11 - Playground for Open Type experiments with CSS.
* [otfcc-cubic2quad](https://github.com/caryll/otfcc-cubic2quad) ⭐ 35 | 🐛 1 | 🌐 JavaScript | 📅 2018-05-26 - Losslessly turn CFF OTF to TTF using otfcc.
* [NType](https://github.com/kevinzweerink/ntype) ⭐ 33 | 🐛 1 | 🌐 JavaScript | 📅 2019-06-03 - 4D Type Extruder.
* [OpenType-SVG Workshop](https://github.com/rocallahan/svg-opentype-workshop) ⭐ 25 | 🐛 1 | 🌐 JavaScript | 📅 2015-11-18 - Web application.
* [bdfparser-js](https://github.com/tomchen/bdfparser-js) ⭐ 24 | 🐛 2 | 🌐 TypeScript | 📅 2026-10-12 - BDF (Glyph Bitmap Distribution) format bitmap font file parser library in TypeScript (JavaScript).
* [code-point-at](https://github.com/sindresorhus/code-point-at) ⚠️ Archived - ES2015 String#codePointAt() ponyfill.
* [canvas-text-opentypejs-shim](https://github.com/shyiko/canvas-text-opentypejs-shim) ⭐ 21 | 🐛 0 | 🌐 JavaScript | 📅 2017-01-17 - Consistent text rendering for <canvas> (backed by OpenType.js).
* [node-sfnt](https://github.com/be5invis/node-sfnt) ⚠️ Archived - SFNT parser and generator for Node.js.
* [Google Fonts Infos](https://github.com/thisarmy/fontsinfo) ⭐ 17 | 🐛 0 | 🌐 JavaScript | 📅 2015-01-14 - Extract info out of the Google Fonts archive.
* [svgfont2svgicons](https://github.com/nfroidure/svgfont2svgicons) ⭐ 16 | 🐛 6 | 🌐 TypeScript | 📅 2024-08-12 - Extract SVG icons from an SVG font.
* [font-toolkit](https://github.com/hsiaosiyuan0/fonts) ⭐ 16 | 🐛 14 | 🌐 TypeScript | 📅 2022-12-06 - Font file manipulating in TypeScript.
* [Minimal-font-generator](https://github.com/Pomax/Minimal-font-generator) ⭐ 14 | 🐛 0 | 🌐 HTML | 📅 2026-07-24 - Font's Hello world.
* [unicode-tr51-emoji](https://github.com/cameronhunter/unicode-tr51-emoji) ⭐ 14 | 🐛 33 | 🌐 JavaScript | 📅 2017-05-04 - Emoji data extracted from Unicode Technical Report #51 v1.0 – v5.0.
* [caryll / shapeops](https://github.com/caryll/shapeops) ⭐ 12 | 🐛 2 | 🌐 JavaScript | 📅 2017-12-01 - Boolean operations and overlap removal for curves.
* [node-fonttools](https://github.com/dfrankland/node-fonttools) ⭐ 10 | 🐛 4 | 🌐 C++ | 📅 2018-07-03 - Native bindings to fonttools to decompile and compile fonts.
* [UCD](https://github.com/ynakajima/ucd) ⭐ 9 | 🐛 4 | 🌐 JavaScript | 📅 2013-04-27 - Unicode Character Database for JavaScript.
* [Character Set Inspector](https://github.com/graphicore/charset-inspector) ⭐ 9 | 🐛 1 | 🌐 JavaScript | 📅 2015-10-29 - Unicode Character Database for JavaScript.
* [unidata](https://github.com/chbrown/unidata) ⭐ 8 | 🐛 2 | 🌐 JavaScript | 📅 2020-05-18 - Unicode Character Database for JavaScript.
* [ideohint](https://github.com/caryll/ideohint-archive) ⚠️ Archived - Optimized hinter for Ideographs. Archived; no longer maintained.
* [sfnt2woff](https://github.com/laoshu133/sfnt2woff) ⭐ 7 | 🐛 0 | 🌐 JavaScript | 📅 2018-05-08 - Convert TTF or OTF to WOFF, support Node.js and Browsers.
* [opentype-geometry](https://github.com/nascherman/opentype-geometry) ⭐ 5 | 🐛 0 | 🌐 JavaScript | 📅 2016-09-29 - Convert Text from OpenType font to three.js 3D.
* [simple-cff-builder](https://github.com/Pomax/simple-cff-builder) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2016-02-19 - Simple CFF builder for testing fonts with different Type2 charstrings.
* [Typefont](https://github.com/boldprogressives/Typefont) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2022-03-04 - First open-source library that detects the font of a text in a image.
* [CharacterMap](https://github.com/bluejamesbond/CharacterMap/) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2022-11-17 - Online Character Map / Glyph / Icon / Font Viewer.
* [unicopedia-plus](https://codeberg.org/tonton-pixel/unicopedia-plus) - Developer-oriented set of Unicode, Unihan, Unikemet & emoji utilities wrapped into one single app, built with Electron.
* [font](https://www.npmjs.com/package/font) - Parse OTF/TTF file format directory from buffers for metadata.

## Python

* [fontTools](https://github.com/fonttools/fonttools) ⭐ 5,396 | 🐛 463 | 🌐 Python | 📅 2027-01-02 - Python library for inspecting and manipulating fonts, including TTX table conversion, subsetting, and variable-font tooling.
* [fontmake](https://github.com/googlei18n/fontmake) ⭐ 909 | 🐛 273 | 🌐 Python | 📅 2026-10-09 - Compile fonts from sources (UFO, Glyphs) to binary (OpenType, TrueType).
* [Font Bakery](https://github.com/googlefonts/fontbakery) ⭐ 724 | 🐛 307 | 🌐 Python | 📅 2025-11-04 - Tools to prepare font families for inclusion in [github.com/google/fonts](https://github.com/google/fonts) ⭐ 21,022 | 🐛 1,724 | 🌐 HTML | 📅 2027-01-02.
* [pyftfeatfreeze](https://github.com/twardoch/fonttools-opentype-feature-freezer) ⭐ 495 | 🐛 21 | 🌐 Python | 📅 2026-12-14 - With pyftfeatfreeze, you can “freeze” some OpenType features into a font.
* [monospacifier.py](https://github.com/cpitclaudel/monospacifier) ⭐ 435 | 🐛 10 | 🌐 Python | 📅 2024-01-30 - Convert variable-pitch fonts to monospace (useful for unicode and indentation-friendly programming).
* [nanoemoji](https://github.com/googlefonts/nanoemoji) ⭐ 338 | 🐛 65 | 🌐 Python | 📅 2026-11-10 - Build color fonts from SVG artwork, including COLRv1 fonts.
* [Noto Tools](https://github.com/googlei18n/nototools) ⭐ 305 | 🐛 100 | 🌐 Python | 📅 2026-12-16 - Noto fonts support tools and scripts.
* [gftools](https://github.com/googlefonts/gftools) ⭐ 290 | 🐛 154 | 🌐 Python | 📅 2026-12-18 - Build, modify, and package fonts for Google Fonts.
* [OpenType-SVG Tools](https://github.com/adobe-type-tools/opentype-svg) ⭐ 233 | 🐛 1 | 🌐 Python | 📅 2024-05-14 - Tools and sample files for making OpenType-SVG fonts.
* [glyphsLib](https://github.com/googlefonts/glyphsLib) ⭐ 211 | 🐛 219 | 🌐 Python | 📅 2026-11-23 - Convert Glyphs source files to UFOs and back.
* [Hyperglot](https://github.com/rosettatype/hyperglot) ⭐ 211 | 🐛 47 | 🌐 Python | 📅 2026-12-22 - Check fonts for language coverage and selected shaping behaviors. Browse the [orthography database](https://hyperglot.rosettatype.com/database) or consult the [database guide](https://github.com/rosettatype/hyperglot/blob/master/README_database.md) ⭐ 211 | 🐛 47 | 🌐 Python | 📅 2026-12-22 for character sets, combining marks, and data sources.
* [Icon Font to PNG](https://github.com/Pythonity/icon-font-to-png) ⭐ 209 | 🐛 8 | 🌐 Python | 📅 2021-04-28 - Python script (and library) for exporting icons from icon fonts (e.g. Font Awesome, Octicons) as PNG images.
* [font-line](https://github.com/source-foundry/font-line) ⭐ 206 | 🐛 5 | 🌐 Python | 📅 2023-05-11 - OpenType vertical metrics reporting and font line spacing adjustment tool.
* [boxDrawing.py](https://github.com/adobe-type-tools/box-drawing) ⭐ 159 | 🐛 1 | 🌐 Python | 📅 2020-08-31 - Python script to draw all the box drawing characters and block elements based on parameters.
* [fontdiff](https://github.com/googlei18n/fontdiff) ⚠️ Archived - Tool for finding visual differences between two font versions.
* [Flat](https://github.com/xxyxyz/flat) ⭐ 131 | 🐛 0 | 🌐 Python | 📅 2024-08-15 - Library for creating and manipulating digital forms of fine arts.
* [uharfbuzz](https://github.com/harfbuzz/uharfbuzz) ⭐ 121 | 🐛 13 | 🌐 Cython | 📅 2026-11-21 - Python bindings for HarfBuzz to shape text and inspect glyph indices and positions.
* [Google Fonts Glyphset Definitions](https://github.com/googlefonts/glyphsets) ⭐ 121 | 🐛 53 | 🌐 Python | 📅 2026-10-15 - Use curated character and glyph inventories for font authoring, with starter files and custom filters for Glyphs.
* [FoundryTools-CLI](https://github.com/ftCLI/FoundryTools-CLI) ⭐ 116 | 🐛 0 | 🌐 Python | 📅 2026-12-27 - Inspect, convert, and modify font binaries and metadata from the command line.
* [RoboFab](https://github.com/robotools/robofab) ⚠️ Archived - Library with objects that deal with data usually associated with fonts and type design. Archived; no longer maintained.
* [pyfontaine](https://github.com/davelab6/pyfontaine) ⚠️ Archived - Python tool to check font files for language/character set support.
* [scfbuild](https://github.com/eosrei/scfbuild/) ⭐ 83 | 🐛 10 | 🌐 Python | 📅 2025-09-04 - Create OpenType-SVG color fonts from a set of SVG source files.
* [glyphNameFormatter](https://github.com/LettError/glyphNameFormatter) ⭐ 82 | 🐛 15 | 🌐 Python | 📅 2026-08-03 - Generate list of glyphnames from unicode names.
* [fontFeatures](https://github.com/simoncozens/fontFeatures) ⭐ 82 | 🐛 21 | 🌐 Python | 📅 2026-12-31 - Inspect and manipulate OpenType font features programmatically.
* [Huerta Tipográfica Letterspacer](https://github.com/huertatipografica/HTLetterspacer) ⭐ 81 | 🐛 1 | 🌐 Python | 📅 2026-12-17 - HT Letterspacer is a tool for spacing fonts.
* [Kernagic](https://github.com/hodefoting/kernagic) ⭐ 77 | 🐛 7 | 🌐 C | 📅 2019-03-27 - Semi-automatic font spacing tool.
* [kern-dump](https://github.com/adobe-type-tools/kern-dump) ⭐ 71 | 🐛 2 | 🌐 Python | 📅 2024-05-03 - Scripts for working with and analyzing kerning information (ATypI 2013).
* [Diffenator 2](https://github.com/googlefonts/diffenator2) ⭐ 71 | 🐛 60 | 🌐 Python | 📅 2026-12-10 - Compare static and variable TrueType font families visually and structurally, and generate proofing documents.
* [Glyph Nanny](https://github.com/typesupply/glyph-nanny) ⭐ 70 | 🐛 14 | 🌐 Python | 📅 2024-04-18 - Live report about potential drawing issues in your glyph.
* [cu2qu](https://github.com/googlei18n/cu2qu) ⚠️ Archived - Cubic-to-quadratic bezier curve conversion.
* [skia-pathops](https://github.com/fonttools/skia-pathops) ⭐ 65 | 🐛 15 | 🌐 Cython | 📅 2026-02-16 - Python bindings for Skia's Path Ops library for Boolean operations on paths.
* [UFO Extractor](https://github.com/typesupply/extractor) ⭐ 63 | 🐛 9 | 🌐 Python | 📅 2026-11-28 - Tools for extracting data from font binaries into UFO objects.
* [FontReport](https://github.com/googlei18n/fontreport) ⚠️ Archived - Tool to create PDF files containing glyph images and information about a font.
* [color-emoji](https://github.com/behdad/color-emoji) ⭐ 61 | 🐛 1 | 🌐 Python | 📅 2015-12-01 - Tool to build color fonts using Google color-font format (CBDT/CBLC).
* [shaperglot](https://github.com/googlefonts/shaperglot) ⭐ 59 | 🐛 37 | 🌐 Rust | 📅 2026-11-17 - Test font files for language support.
* [babelfont](https://github.com/simoncozens/babelfont) ⭐ 59 | 🐛 15 | 🌐 Python | 📅 2027-01-02 - Access and manipulate font formats through a common interface.
* [woffTools](https://github.com/typesupply/woffTools) ⚠️ Archived - Library for working with WOFF files.
* [bdfparser](https://github.com/tomchen/bdfparser) ⭐ 48 | 🐛 4 | 🌐 Python | 📅 2026-10-12 - BDF (Glyph Bitmap Distribution) format bitmap font file parser library in Python.
* [BlackRenderer](https://github.com/fontra/black-renderer) ⭐ 47 | 🐛 7 | 🌐 Python | 📅 2026-05-27 - Render OpenType COLR and COLRv1 color fonts, including variable color data, using multiple graphics backends.
* [statmake](https://github.com/daltonmaag/statmake) ⭐ 42 | 🐛 10 | 🌐 Python | 📅 2026-01-04 - Generate variable-font STAT tables from .stylespace files.
* [unicodedata2](https://github.com/fonttools/unicodedata2) ⭐ 41 | 🐛 3 | 🌐 C | 📅 2026-09-18 - Backport and updates of the Unicode character database for Python.
* [ttfautohint-py](https://github.com/fonttools/ttfautohint-py) ⭐ 34 | 🐛 3 | 🌐 Python | 📅 2026-07-15 - Python wrapper for ttfautohint, an automatic hinter for TrueType fonts.
* [Compositor](https://github.com/typesupply/compositor) ⭐ 31 | 🐛 6 | 🌐 Python | 📅 2023-05-30 - Basic OpenType GSUB and GPOS layout engine.
* [fontquant](https://github.com/googlefonts/fontquant) ⭐ 28 | 🐛 12 | 🌐 Rust | 📅 2027-01-02 - Measure and quantify font properties and technical quality.
* [compreffor](https://github.com/googlei18n/compreffor) ⭐ 26 | 🐛 12 | 🌐 Python | 📅 2026-11-18 - CFF table subroutinizer for FontTools.
* [edf825/SVG-OpenType-Utils](https://github.com/edf825/SVG-OpenType-Utils) ⭐ 12 | 🐛 1 | 🌐 Python | 📅 2013-06-09 - SVG in OpenType Utils (!Old: 2013).
* [PageBot](https://github.com/typenetwork/pagebot) - Scripted page layout program, as application inside Drawbot generating high quality typographic documents that support high quality fonts.
* [DrawBot](https://www.drawbot.com/) - Script drawings and typography on macOS to create specimens, proofs, and visual experiments.

## Java

* [sfntly](https://github.com/googlei18n/sfntly) ⚠️ Archived - Library for Using, Editing, and Creating SFNT-based Fonts.
* [Emoji-Tools](https://github.com/EmojiTools/Emoji-Tools) ⚠️ Archived - Multiple useful tools to help Android and iOS/macOS developers with creating and modifying Emoji Font files.
* [Tehreer-Android](https://github.com/mta452/Tehreer-Android) ⭐ 93 | 🐛 2 | 🌐 C | 📅 2026-12-30 - Library that gives full control over text related technologies such as bidirectional algorithm, open type shaping engine, text typesetting and text rendering.

## Ruby

* [emoji-extractor](https://github.com/tmm1/emoji-extractor) ⭐ 557 | 🐛 10 | 🌐 Ruby | 📅 2023-01-26 - Extracts high-resolution emoji pngs from Apple Color Emoji.ttf.
* [Fontist](https://github.com/fontist/fontist) ⭐ 48 | 🐛 0 | 🌐 Ruby | 📅 2027-01-02 - Find, download and install fonts on Windows, Linux and macOS.
* [font](https://github.com/alyssais/font) ⚠️ Archived - Command-line font manager.
* [Fontisan](https://github.com/fontist/fontisan) ⭐ 4 | 🐛 0 | 🌐 Ruby | 📅 2027-01-01 - Ruby library and command-line tools for analyzing font metadata, tables and glyphs.

## Go

* [freetype](https://github.com/golang/freetype) ⚠️ Archived - Font rasterizer in Go.
* [font](https://github.com/ConradIrwin/font) ⭐ 79 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Parsing OpenType fonts in Golang.
* [checkfont](https://codeberg.org/lapingvino/checkfont) - Checks which system fonts contain the desired characters.

## PHP

* [PHP Font Lib](https://github.com/PhenX/php-font-lib) ⭐ 1,799 | 🐛 25 | 🌐 PHP | 📅 2026-01-20 - Library to read, parse, export and make subsets of different types of font files.
* [JoliTypo](https://github.com/jolicode/JoliTypo) ⭐ 352 | 🐛 0 | 🌐 PHP | 📅 2027-01-01 - Microtypography fixer for the web.
* [PHP SmartyPants](https://github.com/michelf/php-smartypants) ⭐ 113 | 🐛 6 | 🌐 PHP | 📅 2021-08-14 - SmartyPants is a free web typography prettifyier tool for web writers. It easily translates plain ASCII punctuation characters into "smart" typographic punctuation HTML entities.

## Perl

* [Font::TTFMetrics](https://metacpan.org/release/Font-TTFMetrics) - Fast & easy-to-use parser for true-type font (TTF) file.

## Processing

* [Fontastic](https://github.com/andreaskoller/Fontastic) ⭐ 110 | 🐛 3 | 🌐 Java | 📅 2013-06-19 - Processing library to create TrueType font files.

## Clojure

* [opentype.clj](https://github.com/ivarref/opentype.clj) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2018-03-19 - A simple API over OpenType.js for Clojure. Runs on the JVM.

## UFO

[unifiedfontobject.org](http://unifiedfontobject.org)

* [ufo-spec](https://github.com/unified-font-object/ufo-spec) ⭐ 194 | 🐛 55 | 🌐 SCSS | 📅 2026-05-21 - The official Unified Font Object specification source files.
* [ufo2ft](https://github.com/googlei18n/ufo2ft) ⭐ 180 | 🐛 90 | 🌐 Python | 📅 2026-11-23 - UFO to FontTools.
* [ufoJS](https://github.com/graphicore/ufoJS) ⭐ 56 | 🐛 16 | 🌐 JavaScript | 📅 2016-05-19 - JavaScript API for the Unified Font Object.
* [ufoNormalizer](https://github.com/unified-font-object/ufoNormalizer) ⭐ 53 | 🐛 14 | 🌐 Python | 📅 2025-10-03 - Tool that will normalize the XML and other data inside of a UFO.
* [ufoLib](https://github.com/unified-font-object/ufoLib) ⚠️ Archived - Low-level UFO reader and writer.
* [ufoLib2](https://github.com/fonttools/ufoLib2) ⭐ 34 | 🐛 40 | 🌐 Python | 📅 2026-12-28 - Python library for reading, writing and manipulating UFO font sources.

## Tools with GUI

### Non-Free

* [Prototypo](https://github.com/byte-foundry/prototypo) ⭐ 473 | 🐛 110 | 🌐 JavaScript | 📅 2021-05-10 - Web based font generator with a parametric approach.
* [Fontself](https://www.fontself.com) - Adobe Illustrator & Photoshop extensions for creating vector and bitmap fonts by Drag\&Drop. Make fonts the easy way!
* [Robofont](http://doc.robofont.com) - UFO based (Mac only).
* [Glyphs](https://glyphsapp.com) - Font editor (Mac only).
* [FontLab Studio](https://www.fontlab.com/font-editor/fontlab-studio/) - Font editor for font professionals. Version 5 for Mac and Windows.
* [DTL OTMaster](https://www.fontmaster.nl/otmaster.html) - Highly sophisticated application for reviewing, editing and altering tables and contours of fonts with an SFNT file structure, as there are CFF and TTF flavored OpenType fonts, TrueType fonts and TrueType Collection fonts.
* [010 Editor](http://www.sweetscape.com/010editor/) - Professional text and hex editing with Binary Templates technology. [OpenType template](http://pikensoft.com/programs/OpenTypeTemplate.bt).
* [Synalyze It!](https://www.synalysis.net) - Reverse Engineering and Binary File Analysis made easy. [OpenType template](https://www.synalysis.net/Grammars/opentype.grammar).
* [TransType 4](https://www.fontlab.com/font-converter/transtype/) - Universal font converter.

### Free

* [FontForge](https://github.com/fontforge/fontforge) ⭐ 8,175 | 🐛 1,018 | 🌐 C | 📅 2027-01-02 - Free (libre) font editor for Windows, macOS and GNU+Linux.
* [fonteditor](https://github.com/ecomfe/fonteditor) ⭐ 1,497 | 🐛 2 | 🌐 JavaScript | 📅 2025-07-15 - Web-based TTF font editor.
* [Fontra](https://github.com/fontra/fontra) ⭐ 888 | 🐛 210 | 🌐 JavaScript | 📅 2027-01-01 - Open-source browser-based font editor.
* [Runebender](https://github.com/linebender/runebender) ⭐ 803 | 🐛 46 | 🌐 Rust | 📅 2023-06-06 - Experimental font editor written in Rust. Early-stage software, not yet suitable for production use.
* [Birdfont](https://github.com/johanmattssonm/birdfont) ⭐ 569 | 🐛 80 | 🌐 Vala | 📅 2025-11-23 - Font editor which can generate fonts in TTF, EOT, SVG and BF format.
* [TruFont](https://github.com/trufont/trufont) ⭐ 506 | 🐛 95 | 🌐 Python | 📅 2025-12-02 - UFO3 font editor. À l’ancienne.
* [FontGoggles](https://github.com/justvanrossum/fontgoggles) ⭐ 481 | 🐛 66 | 🌐 Python | 📅 2026-12-28 - Font preview and inspection app for macOS with support for OpenType layout and variable fonts.
* [MFEKglif](https://github.com/MFEK/glif) ⭐ 214 | 🐛 28 | 🌐 Rust | 📅 2026-07-22 - Stand-alone viewer and editor for UFO glyphs, part of Modular Font Editor K.
* [OpenType-SVG-Font-Editor](https://github.com/Microsoft/OpenType-SVG-Font-Editor) ⚠️ Archived - OpenType-SVG font editor.
* [SdfFontDesigner](https://github.com/aiekick/SdfFontDesigner) ⭐ 82 | 🐛 12 | 🌐 GLSL | 📅 2025-06-29 - A generator of bitmap font, based on ttf & otf, rendered with custom shaders in glsl.
* [Modular Font Editor K](https://github.com/MFEK/docs) ⭐ 65 | 🐛 2 | 🌐 Makefile | 📅 2022-12-25 - Open-source modular font editor project. See its [design goals](https://github.com/MFEK/docs/blob/master/doc/Why.md) ⭐ 65 | 🐛 2 | 🌐 Makefile | 📅 2022-12-25.
* [MFEKufo](https://github.com/MFEK/ufo) ⭐ 6 | 🐛 0 | 🌐 Rust | 📅 2024-04-16 - UFO font viewer for Modular Font Editor K. Work in progress.
* [Metapolator](https://github.com/metapolator) - Web-based GUI for creating UFO and Metafont fonts.
* [Glyphr Studio](https://twitter.com/glyphrstudio) - Free, web-based font editor, focusing on font design hobbyists.
* [DTL OTMaster Light](https://www.fontmaster.nl/#light) - In the Light editions of dtl OTMaster only the saving of files is disabled. Checking fonts and exporting OpenType Layout features files, be and ik formats, and Character Layout (.cha) files is possible though.
* [TTFEdit](https://sourceforge.net/projects/ttfedit/) - TrueType fonts editor. Allows for editing vector-based glyphs.
* [FontFreeze](https://mutsuntsai.github.io/fontfreeze/) - Web-based tool for freezing variations and features in font.
* [Hibizcus](https://hibizcus.com/) - macOS app for proofing and debugging font shaping for South and Southeast Asian scripts with built-in test data.
* [FontTableViewer](https://glyphsapp.com/tools/fonttableviewer) - macOS app for comparing OpenType tables side by side with the relevant specification.
* [MergeGlyphs](https://glyphsapp.com/tools/mergeglyphs) - macOS app for visually comparing `.glyphs` source files and selectively merging outlines, kerning, and font settings. Available as a free public beta.

## Font Validator

* [OpenType Sanitiser](https://github.com/khaledhosny/ots) ⭐ 315 | 🐛 44 | 🌐 C++ | 📅 2026-12-19 - The OpenType Sanitiser (OTS) parses and serialises OpenType files (OTF, TTF) and WOFF and WOFF2 font files, validating them and sanitising them as it goes.
* [Font Validator](https://github.com/HinTak/Font-Validator) ⚠️ Archived - Tool for testing fonts prior to release. See [Install post for Mac](http://typedrawers.com/discussion/comment/16090/#Comment_16090).
* [Fontspector](https://github.com/fonttools/fontspector) ⭐ 127 | 🐛 165 | 🌐 Rust | 📅 2026-12-31 - Command-line font quality assurance tool written in Rust, a successor to Font Bakery.

## Font Testing Websites

* [Axis-Praxis](https://www.axis-praxis.org/) - Website for playing with OpenType variable fonts in modern browsers.
* [Bulletproof Font Tester](https://www.adamjagosz.com/bulletproof/) - Test your local or remote fonts with the proofing tool developed by a type designer, for type designers. Check out kerning, OpenType features, and language coverage. Explore and animate variation axes in variable fonts.
* [Cyreal.org Font Testing Page](http://www.cyreal.org/Font-Testing-Page/) - The Font Testing Page is a tool primarily intended for type designers to 'Drag and Drop' and quickly test their fonts into a browser (active fork of Impallari's testing page).
* [Font Gauntlet](https://fontgauntlet.com) - The Dinamo Font Gauntlet is a tool for proofing, generating and animating fonts.
* [Wakamai Fondue](https://wakamaifondue.com/) - The tool that answers the question “what can my font do?”
* [TypeNetwork TypeTools](https://typetools.typenetwork.com/) - Layout tools for experimenting with variable fonts in various ways.
* [FontDrop!](https://fontdrop.info/) - Inspect font glyphs, metadata, language coverage, OpenType features, and variations in the browser.
* [Hyperglot Font Checker](https://hyperglot.rosettatype.com/checker) - Check which languages a font supports in the browser. Optional shaping checks process the font on Rosetta's server.

## Miscellaneous

* [Twitter Emoji (Twemoji)](https://github.com/twitter/twemoji) ⭐ 17,856 | 🐛 146 | 🌐 HTML | 📅 2026-07-07 - The Twemoji library offers support for +2k emojis, including skin tone and gender modifiers.
* [EmojiOne](https://github.com/emojione/emojione) ⚠️ Archived - EmojiOne™ is the open emoji standard.
* [Font-Awesome-SVG-PNG](https://github.com/encharm/Font-Awesome-SVG-PNG) ⭐ 3,228 | 🐛 20 | 🌐 JavaScript | 📅 2024-08-21 - Font Awesome split to individual SVG and PNG files of different sizes along with Node.js based generator.
* [Emoj](https://github.com/sindresorhus/emoj) ⭐ 2,428 | 🐛 1 | 🌐 TypeScript | 📅 2026-02-13 - Find relevant emoji from text on the command-line 😮 ✨ 🙌 🐴 💥 🙈.
* [designwithfontforge.com](https://github.com/fontforge/designwithfontforge.com) ⭐ 1,061 | 🐛 61 | 🌐 HTML | 📅 2026-09-20 - Book about how to design new typefaces with FontForge. See [designwithfontforge.com](http://designwithfontforge.com).
* [CSS Utility OpenType](https://github.com/kennethormandy/utility-opentype) ⭐ 496 | 🐛 7 | 🌐 CSS | 📅 2022-04-28 - Simple, CSS utility classes for advanced typographic features. See it [here](http://utility-opentype.kennethormandy.com).
* [homebrew-webfonttools](https://github.com/bramstein/homebrew-webfonttools) ⭐ 360 | 🐛 3 | 🌐 Ruby | 📅 2021-08-18 - Homebrew formulae for font tools.
* [FontTesting Page](https://github.com/impallari/Font-Testing-Page) ⭐ 279 | 🐛 18 | 🌐 PHP | 📅 2024-09-10 - Webpage for testing typefaces.
* [I Can Variable Font](https://github.com/scribbletone/i-can-variable-font) ⭐ 154 | 🐛 0 | 📅 2019-01-18 - Tips for making variable fonts.
* [Font Falsehoods](https://github.com/RoelN/Font-Falsehoods) ⭐ 140 | 🐛 6 | 📅 2018-01-23 - Falsehoods programmers believe about fonts.
* [AGL & AGLFN](https://github.com/adobe-type-tools/agl-aglfn) ⭐ 113 | 🐛 4 | 📅 2019-10-31 - AGL / AGLFN (Adobe Glyph List / For New Fonts) simply provides mappings from glyph names to Unicode scalar values. [See specification](https://github.com/adobe-type-tools/agl-specification) ⭐ 71 | 🐛 1 | 📅 2019-08-22.
* [ofont](https://github.com/raphaelbastide/ofont) ⭐ 95 | 🐛 30 | 🌐 HTML | 📅 2016-04-21 - Web interface for font collections (used by usemodify.com)
* [Git for Type Designers](https://github.com/frankrolf/git-for-type-designers) ⭐ 92 | 🐛 1 | 📅 2016-01-21
* [unicodes](https://github.com/jessetane/unicodes) ⭐ 82 | 🐛 12 | 🌐 JavaScript | 📅 2017-11-17 - Browse all of the unicodes.
* [The State of Web Type](https://github.com/bramstein/stateofwebtype) ⭐ 66 | 🐛 12 | 🌐 JavaScript | 📅 2017-11-18 - "Can I Use" for typography.
* [Type Facet](https://github.com/charlesmchen/typefacet) ⭐ 56 | 🐛 2 | 🌐 Python | 📅 2012-10-21 - Collection of Python scripts for working with fonts. See [TypeFacet Autokern](http://charlesmchen.github.io/typefacet/topics/autokern/index.html)
* [Kernall](https://github.com/n8willis/kernall) ⭐ 49 | 🐛 0 | 📅 2016-04-25 - Kerning and letterspacing research.
* [Crypto Puzzles](https://github.com/ruppde/crypto_puzzles) ⭐ 37 | 🐛 1 | 🌐 Python | 📅 2024-04-11 - Functions for encryption and steganography as puzzles or brain teasers.
* [OpenType Feature Bundle](https://github.com/brew/opentype-feature-bundle) ⭐ 36 | 🐛 9 | 📅 2019-03-22 - Syntax highlighting and snippets for OpenType feature development in TextMate/Sublime Text.
* [Alfred Special Characters](https://github.com/typefacts/alfred-special-characters) ⭐ 33 | 🐛 0 | 🌐 Python | 📅 2026-08-16 - Typefacts Special Characters Workflow for Alfred 3.
* [OpenType feature reference](https://github.com/opensource-opentype/features) ⭐ 22 | 🐛 0 | 🌐 HTML | 📅 2015-07-17 - Documentation and other info about advanced font features.
* [OpenType\_Table\_Source](https://github.com/Monotype/OpenType_Table_Source) ⭐ 16 | 🐛 7 | 🌐 JavaScript | 📅 2017-02-22 - Documentation for Monotype's OpenType Layout Source File Format.
* [jenskutilek/TypoLabs2016](https://github.com/jenskutilek/TypoLabs2016) ⭐ 16 | 🐛 0 | 🌐 Python | 📅 2022-08-12 - Code examples from Jens Kutilek's TypoLabs workshop.
* [Type Tools dotfiles](https://github.com/benkiel/dotfiles) ⭐ 14 | 🐛 0 | 🌐 Shell | 📅 2019-09-03 - Setup for type tools.
* [TypeDrawers](http://typedrawers.com) - Discussion forum for professionals and enthusiasts in the fields of typeface design, lettering, and typography.
* [Font Squirrel Webfont Generator](https://www.fontsquirrel.com/tools/webfont-generator) - Upload OTF or TTF fonts, receive webfonts.
* [UseModify](https://usemodify.com) - Open Source typefaces.
* [Typomanie.fr Ressources](http://typomanie.fr/ressources/)
* [Drawing good paths Tutorial](https://glyphsapp.com/tutorials/drawing-good-paths) - Badly drawn outlines can cause headache. Your letters may look mangled or not appear at all. You can avoid these difficulties if you keep a few basic rules in mind.
* [Deep Into OpenType Features](https://web.archive.org/web/20190916123318/https://blog.ricardofilipe.com/post/deep-into-opentype-features) - What are OpenType features? Archived article.
* [Typographic terms](https://www.monotype.com/resources/typographic-terms) - Glossary of typography terms.
* [Emoji Wrap Monthly Newsletter](http://emojiwrap.com) - Bite-sized summary of what's happening in the world of emoji and Unicode.
* [FDBP](http://silnrsi.github.io/FDBP/) - Font Development Best Practice documentation.
* [UnicodeChecker](http://earthlingsoft.net/UnicodeChecker/) - Explore and convert Unicode.
* [Method of Action](http://method.ac) - Collection of tools, games and articles to help you learn design.
* [Encodings and character sets for Programmers](http://kunststube.net/encoding/) - What every programmer absolutely, positively needs to know about encodings and character sets to work with text.
* [Typography Supply](http://typography.supply) - An inventory of typographic tools.
* [The Terrible Secret of OpenType Glyph Substitution](http://ansuz.sooke.bc.ca/entry/131)
* [You, Me And The Emoji: Character Sets, Encoding And Emoji](https://www.smashingmagazine.com/2016/11/character-sets-encoding-emoji/)
* [Emoji Rolodex](https://www.emojicopy.com/#emojicodes) - Resourceful links to emoji-related sites, plug-ins, and apps.
* [W3C - Fonts on the Web](https://www.w3.org/Fonts/) - Fonts on the Web.
* [W3C - WebFonts Working Group](https://www.w3.org/Fonts/WG/)
* [No @font-face Syntax will ever be Bulletproof, Nor Should It Be](https://calendar.perfplanet.com/2016/no-font-face-bulletproof-syntax/)
* [Typography is impossible](https://medium.engineering/typography-is-impossible-5872b0c7f891) - The practical guide to why laying out type never quite does what you want.
* [JavaScript has a Unicode problem](https://mathiasbynens.be/notes/javascript-unicode) - The way JavaScript handles Unicode is… surprising, to say the least.
* [Letterpress Digest](http://letterpressdigest.com) - The new podcast about letterpress.
* [Calligraphr](https://www.calligraphr.com) - Convert your handwriting to a font file.
* [Coding Font](https://www.codingfont.com) - Gamified experience to help you find your ideal coding font through a playful comparison tool.
* [Google Fonts Knowledge](https://fonts.google.com/knowledge) - Guides to typography, choosing typefaces, and using variable fonts.
* [Variable Fonts](https://v-fonts.com/) - Interactive catalog for exploring variable typefaces and their axes.
* [Typewolf](https://www.typewolf.com/) - Typography examples, font identification, and pairing ideas.
* [Fontshare](https://www.fontshare.com/) - Free quality fonts site, for personal and commercial use. Launched by the Indian Type Foundry.

## Fonts

* [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) ⭐ 65,619 | 🐛 44 | 🌐 CSS | 📅 2026-10-17 - Collection of icon-patched programming fonts and tools for patching fonts.
* [Iosevka](https://github.com/be5invis/Iosevka) ⭐ 23,592 | 🐛 97 | 🌐 JavaScript | 📅 2026-12-31 - Slender typeface for code, from code.
* [Inter](https://github.com/rsms/inter) ⭐ 20,256 | 🐛 157 | 🌐 Python | 📅 2024-11-19 - Variable font family designed for readability on computer screens.
* [Source Han Sans](https://github.com/adobe-fonts/source-han-sans) ⭐ 17,658 | 🐛 165 | 🌐 Python | 📅 2025-06-25 - Set of OpenType/CFF Pan-CJK fonts.
* [Source Han Serif](https://github.com/adobe-fonts/source-han-serif) ⭐ 9,928 | 🐛 75 | 🌐 Shell | 📅 2024-07-30 - Set of OpenType/CFF Pan-CJK fonts.
* [Hasklig](https://github.com/i-tu/Hasklig) ⭐ 5,709 | 🐛 44 | 🌐 Python | 📅 2022-02-19 - Code font with monospaced ligatures.
* [Noto Emoji](https://github.com/googlei18n/noto-emoji) ⭐ 5,247 | 🐛 130 | 🌐 Python | 📅 2026-12-14 - Color and Black-and-White Noto emoji fonts, and tools for working with them.
* [Noto Fonts](https://github.com/googlei18n/noto-fonts) ⚠️ Archived - Noto’s goal is to provide a beautiful reading experience for all languages.
* [Overpass](https://github.com/RedHatBrand/Overpass) ⭐ 2,106 | 🐛 46 | 🌐 Makefile | 📅 2023-07-20 - Open source font family inspired by Highway Gothic.
* [Twitter Color Emoji Font](https://github.com/eosrei/twemoji-color-font) ⭐ 1,950 | 🐛 43 | 🌐 Makefile | 📅 2026-06-25 - Color emoji OpenType-SVG font using Twitter Unicode 9.0 emoji with diversity and country flags.
* [EmojiOne OpenType-SVG](https://github.com/eosrei/emojione-color-font) ⚠️ Archived - Color emoji OpenType-SVG font using EmojiOne Unicode 9.0 emoji with diversity and country flags.
* [FiraSystemFontReplacement](https://github.com/jenskutilek/FiraSystemFontReplacement) ⚠️ Archived - Modified version of the Fira Sans fonts to replace the default system font on macOS 10.10 and 10.11.
* [Raleway](https://github.com/theleagueof/raleway) ⭐ 631 | 🐛 11 | 📅 2021-07-27 - Elegant sans-serif, designed in a single thin weight.
* [wavefont](https://github.com/audio-lab/wavefont) ⭐ 478 | 🐛 4 | 🌐 JavaScript | 📅 2026-12-12 - Typeface for rendering data: waveforms, spectrums, diagrams, bars etc.
* [EmojiOne COLR/CPAL](https://github.com/mozilla/twemoji-colr) ⭐ 411 | 🐛 15 | 🌐 JavaScript | 📅 2024-03-28 - EmojiOne font in COLR/CPAL layered format.
* [Bungee](https://github.com/djrrb/Bungee/) ⭐ 386 | 🐛 10 | 🌐 Python | 📅 2026-11-13 - Chromatic signage typeface for vertical and horizontal setting.
* [Crimson Pro](https://github.com/Fonthausen/CrimsonPro) ⭐ 352 | 🐛 0 | 🌐 Shell | 📅 2026-10-08 - The Crimson Text typeface.
* [Firefox OS Emojis](https://github.com/mozilla/fxemoji) ⭐ 336 | 🐛 8 | 🌐 Python | 📅 2024-03-10 - Emoji set from Mozilla available as SVGs and TTF font.
* [SansBullshitSans Font](https://github.com/RoelN/SansBullshitSans) ⚠️ Archived - Every buzzword will be replaced by a Comic Sans-styled censorship bar.
* [Adobe Blank](https://github.com/adobe-fonts/adobe-blank) ⭐ 227 | 🐛 0 | 🌐 PostScript | 📅 2019-12-03 - Maps 1,111,998 Unicode code points to 2,048 non-spacing and non-marking glyphs.
* [Adobe Variable Font Prototype](https://github.com/adobe-fonts/adobe-variable-font-prototype) ⭐ 150 | 🐛 2 | 🌐 Python | 📅 2022-08-09 - Variable font example in OpenType-CFF2 & TrueType formats.
* [Microsoft open source fonts](https://github.com/Microsoft/fonts) ⭐ 148 | 🐛 9 | 📅 2022-11-28 - Central location to share Microsoft's open source fonts.
* [The Gilbert Font](https://github.com/Fontself/TypeWithPride) ⭐ 91 | 🐛 4 | 📅 2019-05-28 - OpenType-SVG font named after Gilbert Baker, the creator of the rainbow flag.
* [Adobe NotDef](https://github.com/adobe-fonts/adobe-notdef) ⭐ 83 | 🐛 0 | 🌐 PostScript | 📅 2019-12-03 - Maps 1,111,998 Unicode code points to 2,048 .notdef glyphs.
* [Adobe Fonts / Source Emoji](https://github.com/adobe-fonts/source-emoji) ⭐ 78 | 🐛 3 | 🌐 HTML | 📅 2025-10-28 - Source Emoji is an emoji font project that began development in order to provide monochrome representative glyphs to the Unicode Consortium for emoji candidates that have been accepted by the UTC (Unicode Technical Committee) but have not yet been fully ratified to become a part of the official standard.
* [Adobe Blank 2](https://github.com/adobe-fonts/adobe-blank-2) ⭐ 33 | 🐛 0 | 🌐 PostScript | 📅 2022-07-22 - Based on Adobe Blank, and differs mainly in that the number of glyphs has been reduced to only two, thanks to the Format 13 'cmap' subtable.
* [BuffaloGals](https://github.com/TrueTyper/BuffaloGals) ⭐ 29 | 🐛 0 | 📅 2017-04-19 - Buffalo Gals is one of the very first “Variable Fonts”, originally made in 1992 for an Apple TrueType GX developer CD.
* [Compyx](https://github.com/RoelN/Compyx) ⭐ 25 | 🐛 1 | 🌐 HTML | 📅 2018-03-17 - 8-bit Multicolor OpenType font.
* [Nanofont](https://github.com/bramstein/nanofont) ⭐ 20 | 🐛 1 | 🌐 Makefile | 📅 2015-02-02 - Nano font for testing font format support (TrueType, WOFF, WOFF2).
* [LapisLegit](https://github.com/RoelN/LapisLegit) ⭐ 20 | 🐛 8 | 🌐 HTML | 📅 2021-10-14 - OpenType-SVG testfont.
* [AIFont](https://github.com/Denly/AIFont) ⭐ 19 | 🐛 0 | 🌐 Python | 📅 2016-04-01 - Chinese font generated using artificial intelligence.
* [Multicoloure](https://github.com/xerographer/multicoloure-font) ⭐ 18 | 🐛 1 | 🌐 Makefile | 📅 2016-06-07 - OpenType-SVG color font based on Multicolore Vector Typeface.
* [Reinebow](https://github.com/xerographer/reinebow-color-font) ⭐ 15 | 🐛 0 | 🌐 Makefile | 📅 2016-06-06 - OpenType-SVG color font.
* [TestFont](https://github.com/OpenType/TestFont) ⭐ 13 | 🐛 0 | 📅 2016-05-30 - Font family for testing OpenType implementations.
* [Blackout](https://github.com/RoelN/Blackout) ⭐ 10 | 🐛 0 | 🌐 HTML | 📅 2017-04-10 - One font to blackout them all.
* [Freizer](https://github.com/xerographer/freizer-color-font) ⭐ 9 | 🐛 1 | 🌐 Makefile | 📅 2016-06-07 - OpenType-SVG color font.
* [null-ttf](https://github.com/grzegorzrolek/null-ttf) ⭐ 8 | 🐛 0 | 🌐 Makefile | 📅 2016-02-27 - This font is null. It's the smallest possible TrueType binary still valid on macOS and with most of its bytes wiped out.
* [CFF opcode test fonts](https://github.com/Pomax/cff-opcode-fonts) ⭐ 8 | 🐛 3 | 📅 2017-03-11 - OTF fonts for testing CFF opcode support.
* [Width Test](https://github.com/adobe-fonts/width-test) ⭐ 5 | 🐛 0 | 🌐 PostScript | 📅 2019-12-03 - For testing width-related GSUB features, specifically 'fwid' (Full Widths), 'hwid' (Half Widths), 'twid' (Third Widths), and 'qwid' (Quarter Widths).
* [fontwr-fonts](https://github.com/raphaklaus/fontwr-fonts) ⭐ 4 | 🐛 1 | 🌐 PureBasic | 📅 2016-10-13 - Fonts repository for fontwr.
* [Bixa Color](https://pixelambacht.nl/2016/building-bixa-color/) - Article about building a color font for the web.
* [Aerial Bold](https://web.archive.org/web/20211226052158/http://type.aerial-bold.com/tw/) - First map and typeface of the earth. Archived website.
* [Open Emoji](https://twitter.com/OpenEmoji) - Will provide open and free access to visual communications technology, namely emoji, for the entire universe.
* [oldschool-pc-fonts](https://int10h.org/oldschool-pc-fonts) - The world's biggest collection of classic text mode fonts, system fonts and BIOS fonts from DOS-era IBM PCs and compatibles - preserving raster typography from pre-GUI times.

For more, check [awesome-fonts](https://github.com/brabadu/awesome-fonts) ⭐ 2,132 | 🐛 1 | 📅 2027-01-01!

## TrueType

* [Truetype font software](http://luc.devroye.org/ttsoftware-index.html) - List (Big!) with descriptions [here](http://luc.devroye.org/ttsoftware.html).

## Publications

* [Fonts & Encodings](http://shop.oreilly.com/product/9780596102425.do) - From Advanced Typography to Unicode and Everything in Between [Google Books Preview](https://books.google.fr/books?id=qrElYgVLDwYC\&printsec=frontcover#v=onepage\&q\&f=false).
* [Unicode Explained](http://shop.oreilly.com/product/9780596101213.do) - There are hundreds of different encoding systems for mapping characters to numbers, but Unicode promises a single mapping. [Google Books Preview](https://books.google.fr/books?id=lxndiWaFMvMC\&printsec=frontcover#v=onepage\&q\&f=false).
* [Footnotes](https://www.footnotes.ch/) - Print periodical on applied research in type design, published by La Police since 2016. [Selected articles online](https://lapolice.ch/stories/).
* [Butterick’s Practical Typography](https://practicaltypography.com/) - Online book about choosing and using type, text formatting, and page layout.

## Videos

* [Talks from TYPO conferences](https://www.typotalks.com/videos/)
* [Tales of ⌧! Can You Tell Your Story When Your Character Is Undefined?! by Persa Zula](https://github.com/pzula/tales-of-notdef) ⭐ 3 | 🐛 0 | 🌐 Ruby | 📅 2018-06-01

## Contribute

Read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request or an [issue](https://github.com/Jolg42/awesome-typography/issues). We currently accept new-resource recommendations only from independent users, not their owners, maintainers, employees, sponsors, or paid promoters. Explain what you used the resource for and what it offers beyond existing entries. Corrections and updates to existing entries remain welcome.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
