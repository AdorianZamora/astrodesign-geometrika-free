# Astrodesign Geometrika Free

![Astrodesign Geometrika Free](preview.png)

A free astrological glyph font by [AstroDeSign](https://astrodesign.es): the twelve zodiac signs and the ten planets from the Sun to Pluto, in **Light** and **Regular**. Every glyph is built only from perfect circles and straight lines, with a single stroke width per weight, so signs and planets share height, weight and baseline and read evenly in a line.

**[Live specimen](https://adorianzamora.github.io/astrodesign-geometrika-free/)** · **[Full version](https://astrodesign.es/producto/astrodesign-geometrika/)**

## What is included

- `fonts/ttf/` and `fonts/woff2/`: Light (300) and Regular (400).
- `svg/light/` and `svg/regular/`: one SVG per glyph, `fill="currentColor"`.
- `css/geometrika-free.css`: `@font-face` rules and one class per glyph.
- `glyphs.json`: name, key and Unicode for every glyph.
- `index.html`: specimen page.

## Install

```bash
npm install astrodesign-geometrika-free
```

Or download this repository and copy the files you need.

## Use

```html
<link rel="stylesheet" href="node_modules/astrodesign-geometrika-free/css/geometrika-free.css">

<span class="agk">♈ ☉</span>                      <!-- real Unicode characters -->
<span class="agk">a n</span>                      <!-- or the keys -->
<i class="agk agk-leo" aria-hidden="true"></i>    <!-- or a class -->
<span class="agk agk-light">♌</span>             <!-- Light weight -->
```

Pluto answers to both U+2BD3 (the astrological form) and U+2647.

Use the Unicode characters in native apps (iOS, Android, Flutter, React Native): register the TTF files and set the font family to `Astrodesign Geometrika Free`. Unicode emoji presentation can be avoided by adding the text variation selector `U+FE0E` after the character.

Uppercase letters show the same glyphs as lowercase. Other keys show the AstroDeSign logo.

## Glyphs

| | Name | Key | Unicode |
|---|---|---|---|
| <img src="svg/readme/aries.svg" height="32" alt="Aries"> | Aries | `a` | U+2648 |
| <img src="svg/readme/taurus.svg" height="32" alt="Taurus"> | Taurus | `b` | U+2649 |
| <img src="svg/readme/gemini.svg" height="32" alt="Gemini"> | Gemini | `c` | U+264A |
| <img src="svg/readme/cancer.svg" height="32" alt="Cancer"> | Cancer | `d` | U+264B |
| <img src="svg/readme/leo.svg" height="32" alt="Leo"> | Leo | `e` | U+264C |
| <img src="svg/readme/virgo.svg" height="32" alt="Virgo"> | Virgo | `f` | U+264D |
| <img src="svg/readme/libra.svg" height="32" alt="Libra"> | Libra | `g` | U+264E |
| <img src="svg/readme/scorpio.svg" height="32" alt="Scorpio"> | Scorpio | `h` | U+264F |
| <img src="svg/readme/sagittarius.svg" height="32" alt="Sagittarius"> | Sagittarius | `i` | U+2650 |
| <img src="svg/readme/capricorn.svg" height="32" alt="Capricorn"> | Capricorn | `j` | U+2651 |
| <img src="svg/readme/aquarius.svg" height="32" alt="Aquarius"> | Aquarius | `k` | U+2652 |
| <img src="svg/readme/pisces.svg" height="32" alt="Pisces"> | Pisces | `l` | U+2653 |
| <img src="svg/readme/sun.svg" height="32" alt="Sun"> | Sun | `n` | U+2609 |
| <img src="svg/readme/moon.svg" height="32" alt="Moon"> | Moon | `m` | U+263D |
| <img src="svg/readme/mercury.svg" height="32" alt="Mercury"> | Mercury | `q` | U+263F |
| <img src="svg/readme/venus.svg" height="32" alt="Venus"> | Venus | `p` | U+2640 |
| <img src="svg/readme/mars.svg" height="32" alt="Mars"> | Mars | `o` | U+2642 |
| <img src="svg/readme/jupiter.svg" height="32" alt="Jupiter"> | Jupiter | `s` | U+2643 |
| <img src="svg/readme/saturn.svg" height="32" alt="Saturn"> | Saturn | `t` | U+2644 |
| <img src="svg/readme/uranus.svg" height="32" alt="Uranus"> | Uranus | `u` | U+2645 |
| <img src="svg/readme/neptune.svg" height="32" alt="Neptune"> | Neptune | `v` | U+2646 |
| <img src="svg/readme/pluto.svg" height="32" alt="Pluto"> | Pluto | `r` | U+2647, U+2BD3 |

## Licence

Free for personal and commercial use, **including websites and apps**, under the [Astrodesign Geometrika Free License](LICENSE.txt) ([versión en español](LICENCIA.md)). Websites and apps must show this credit in their credits, about screen, footer or documentation:

> Astrological glyphs: Astrodesign Geometrika Free by AstroDeSign (https://astrodesign.es)

You may share the unmodified files with the licence. You may not sell them, modify them or rebuild them into another font or icon set, or use them to train AI models.

## Full version

**Astrodesign Geometrika** has 71 glyphs (adds asteroids, lunar nodes, Lilith, angles, aspects, elements and Moon phases), signs inside circles, weights from 300 to 700, a 0 to 12 degree slant, the Outline family, variable fonts and licences for teams, web and apps.

[![Astrodesign Geometrika full version: circled signs in motion, variable weight](media/full-version-motion.webp)](https://astrodesign.es/producto/astrodesign-geometrika/)

[Get the full version at astrodesign.es](https://astrodesign.es/producto/astrodesign-geometrika/)

---

Designed by **Adrián Zamora (Adorian)**, astrologer and type designer, trained at the Escola d’Art i Superior de Disseny de València. © 2019–2026 AstroDeSign.
