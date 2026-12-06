---
name: visual-design
description: Make slide decks, promo images, posters, game screens and UIs look distinctive instead of generic AI defaults. Use when a visual needs a deliberate aesthetic direction, or when a design looks templated or AI-made.
---

# Visual design

## When to use it

- The user asks for a PPT sample, a promo image, a poster, a game screen, a UI, a web page, or any visual that needs to look good, not just work.

- A visual looks generic, templated, or "AI-made" and needs to be made distinctive.

- You are about to generate an image, build a slide deck, design a game HUD, or lay out a page and want a clear aesthetic direction before you start.

- The user asks how to make something more beautiful, or why a design looks cheap or flat.

## Ground the design in the subject matter

- Identify the subject, the audience, and the design's primary job before you choose any color or font, and confirm it with the user if it is unclear.

- Let the subject's industry, materials, and vernacular drive the visual choices, because a design for a children's toy looks nothing like a design for a financial dashboard.

- Build with the brief's real content throughout, not placeholder text, because copy can make a design feel as templated as the layout itself.

## Choose color deliberately

- Build a core palette of 4 to 6 named hex values before you build anything, and use only those colors plus their tints.

- Give each color a role (background, surface, text, accent, danger) and keep the roles consistent across every screen or slide.

- Spend the boldness in one place: use one accent color for the memorable element and keep everything else quiet, because two loud colors fight and neither wins.

- Avoid the default AI palettes: warm cream with terracotta, near-black with acid green, and purple-blue gradients used as decoration.

## Choose typography deliberately

- Use one typeface family, or two that are clearly distinct, and assign each a role (display versus body).

- Never use Inter, Roboto, Arial, or system fonts as the display face, because they are the commonest tell of a generated page.

- Set a clear type scale with intentional weights and spacing, and keep body line lengths under 80 characters.

- Avoid accenting a single word in a headline with italic, bold, or a different color, and avoid all-caps labels and unnecessary eyebrow labels above headings.

## Build visual hierarchy and layout

- Open with the most characteristic thing in the subject's world: a headline, an image, a number, or an interactive moment, chosen deliberately.

- Use structural devices (borders, numbering, dividers, labels) to encode information, not to decorate, and only number things that are actually a sequence.

- Vary the layout across screens or slides instead of chopping everything into identical rounded cards with the same shadow and the same border-radius.

- Leave generous whitespace around the one memorable element and cut any decoration that does not serve the brief.

## Use motion and effects sparingly

- Use non-user-triggered motion for one orchestrated moment only, such as a page-load sequence or a single reveal, not a fade-and-slide-up on every section.

- Let motion answer a person's action (opening, expanding, confirming) so it shows what changed.

- Keep shader effects, gradients, and scenes for tech, gaming, and software subjects, and use real photographs for local shops, cafes, and everyday products.

## Work in two passes

- First, brainstorm a short design plan: color (4 to 6 named hex values), type (the typefaces and their roles), layout (a one-sentence concept plus an ASCII wireframe), and principles (what makes this design unique).

- Review that plan against the brief before building, and revise any part that reads like the generic default you would produce for any similar brief.

- Only after the plan is confirmed should you start building, following the revised plan.

- When you build, critique your own work as you go, and take a screenshot to review if the environment supports it, because a picture is worth 1000 tokens.

## Critique before you deliver

- Check that the design does not match any of the five AI-default traits: warm cream with terracotta, near-black with acid green, broadsheet hairlines with dense columns, identical SaaS cards with one border-radius and one soft shadow, or template chrome (tracked-out all-caps eyebrow, middle-dot meta strings, spaced em-dash labels, tinted near-black, monospace data labels, arrow appended to links).

- Check that the boldness is spent in one place and everything around it is quiet and disciplined.

- Check that the design works at mobile width, has visible keyboard focus, respects reduced motion, and uses a harmonious palette.

- Remove one decorative element before you call the design finished, following the Chanel rule of taking one accessory off before leaving the house.

## Common pitfalls

- Starting to build before choosing an aesthetic direction, which guarantees the generic default.

- Using a purple-blue gradient, identical rounded cards, and Inter as the font, which is the most recognizable AI look.

- Numbering sections 01, 02, 03 when the content is not a sequence.

- Adding motion to every element instead of one deliberate moment.

- Writing clever copy instead of plain, specific words that help the user navigate.

- For PPT samples: filling every slide with the same card layout and the same bullet style, instead of varying the layout and letting one slide carry the big idea.

- For promo images: centering everything and using the same stock-photo-plus-headline formula, instead of picking one strong visual and letting the text support it.

- For game screens: using the same dark background and neon accent on every screen, instead of letting the game's own world (city, night, neon, desert) set the palette.


## Websites

- [Google Fonts](https://fonts.google.com/) for distinctive typefaces. Pick a display face that fits the subject instead of defaulting to Inter or Roboto, and verify the font supports the characters the design needs.

## Source

- Adapted from Anthropic's official `frontend-design` skill (MIT license), https://github.com/anthropics/skills/tree/main/skills/frontend-design. The original is web-focused; this version extends the same principles to PPT slides, promo images, and game screens.
