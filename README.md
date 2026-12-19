# Sapphire

A muted, dark-navy take on Atom One Dark for VS Code. It keeps One Dark's familiar
syntax colors and puts them on a deep blue base, tuned for long sessions.

## Palette

| Role           | Color     | Used for                             | Contrast (WCAG / APCA) |
| -------------- | --------- | ------------------------------------ | ---------------------- |
| Editor bg      | `#1B2333` | editor                               |                        |
| Sidebar / tabs | `#161D2B` | sidebar, tabs, panels, terminal      |                        |
| Borders        | `#0E141F` | hairlines between panes              |                        |
| Foreground     | `#B5BECE` | text, variables                      | 8.4 / Lc 64            |
| Comments       | `#738199` | comments (italic)                    | 4.0 / Lc 32            |
| Red            | `#E18F91` | parameters, properties, `self`       | 6.4 / Lc 51            |
| Orange         | `#D9A072` | numbers, constants, enum members     | 6.9 / Lc 55            |
| Yellow         | `#DFC584` | types, classes, namespaces           | 9.3 / Lc 70            |
| Green          | `#A0CF91` | strings                              | 8.9 / Lc 67            |
| Cyan           | `#68C4C9` | operators, macros, decorators, regex | 7.7 / Lc 60            |
| Blue           | `#84BBF4` | functions, methods                   | 7.8 / Lc 61            |
| Purple         | `#BA90D9` | keywords, lifetimes                  | 6.1 / Lc 49            |

## Design

Every color is defined in [OKLCH](https://oklch.com), a color space where equal
lightness numbers look equally bright, so the rules below can be checked rather
than eyeballed.

- **One hue for every surface.** Backgrounds, borders and UI text all share the
  same navy hue at low chroma. Panels are told apart by lightness only
  (border → sidebar → editor → popups), the way light and shadow work, so
  nothing fights the code for attention.
- **Not too blue, not too dark.** The base is a desaturated navy, not pure black
  and not saturated blue. Pure black next to light text causes halation (text
  seems to glow and smear), and strongly saturated backgrounds tire the eye.
- **Even syntax colors.** The seven accents sit in a narrow lightness band with
  similar chroma, so no color shouts. Small lightness differences are kept on
  purpose so that pairs which look alike to color-blind readers (blue/purple,
  orange/green) still differ in brightness.
- **Softer red.** Saturated red on blue appears to float or shimmer
  (chromostereopsis), so red is the least saturated accent.
- **Yellow a touch lighter.** At the same OKLCH lightness yellow looks olive and
  dull, so it gets a little extra.
- **No pure white text.** Body text sits around 8:1 contrast: easy to read
  without glare. Active elements step up to about 11:1.
- **Readable comments.** One Dark's comments are about 2.9:1 and hard to read.
  Here they are 4.0:1: still clearly secondary, but legible.
- **Less is more.** Punctuation is dimmed so names and values carry the weight.
  Variables stay plain text color.
- **Clear highlight order.** Every highlight is translucent and uses one accent
  hue, from strongest to weakest: selection, current find match (bright
  border), other copies of the selected text (outline), other find matches,
  and the symbol under the cursor (neutral tint, with an outline where it is
  written to). Each one looks different, and none of them covers another.
