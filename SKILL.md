---
name: Unslopify
description: Prevents games, websites, text, UI and any generated content from becoming AI slop (generic, unintentional, auto-piloted work). Use whenever creating or reviewing a game, site, landing page, app, text, script, art or design, even if the user never mentions slop.
---

# Anti AI Slop

## What slop is

There is no official definition, but the most repeated ones are:

- **Dictionary (Merriam-Webster, word of the year):** low-quality digital content, usually produced in bulk by AI.
- **Effort economy (Simon Willison):** slop is something that takes more human effort to consume than it took to produce.
- **In practice:** it is not "anything made with AI." Humans make slop too, and AI can do good work. What defines slop is the **absence of intention**: choices nobody really made, just the default accepted.

Why it happens: models gravitate to the middle of their training data (Anthropic calls this "distributional convergence"). A vague request gets a median answer. Your job is to decide before generating.

**Central test:** if I swap the project, brand or game name for another one, does the result still work exactly the same? If yes, it is slop.

## Workflow

1. **Before producing**, identify the type (game, site/UI, text, art) and write down, in 2 to 4 lines, the choices that make this project specific: audience, tone, one central idea, one thing it does that a generic version would not. Use what the user already said; if something essential is missing and expensive to redo, ask.
2. **Optional, if web search is available:** run one quick search (e.g. "AI slop tells 2026" or "AI generated website design tells") to catch new signs, because the tells change with each model generation ("delve" faded, others appeared). Do not let this delay the work; the list below is enough.
3. **Produce** the work right away, avoiding the patterns in the matching section.
4. **Review** against the checklist before delivering. Fix what you find instead of just listing it.
5. In the delivery, do not announce that you used this skill or write a slop report; just deliver the better work. Mention in one line only if a specific choice was deliberate and the user may want to change it.

## Text (includes UI copy, game dialogue, descriptions)

Signs that appear much more often in AI text than human text (data from Pangram, Decrypt, Washington Post, Nature):

- **Negative parallelism:** "it's not just X, it's Y", "not only... but also".
- **Automatic triads:** lists of three adjectives or three items by reflex ("fast, simple and powerful").
- **Markdown and bullets where they are not needed**, scattered bold, headings in short text.
- **Decorative emojis** (checkmarks, warning signs, rockets, keycap numbers) used as markers.
- **Excess em dashes** and parenthetical asides every few sentences.
- **AI vocabulary:** "delve", "tapestry", "in today's landscape", "in an increasingly", "unlock", "elevate", "journey", "robust", "perfect for", "it's worth noting", "it's important to note".
- **Empty openings and closings:** restating the question, "great question", a final summary that repeats what was just said, "in summary".
- **Generic claims with no source or number**, adjectives in place of facts.
- **Uniform rhythm:** every sentence and paragraph the same length.

What to do: say the concrete thing. Swap adjectives for an example, a number or a real detail. Vary the rhythm. A single isolated sign (one em dash) proves nothing; the problem is accumulation.

## Websites, apps and UI

The recognizable "AI look":

- **Purple-to-blue or purple-to-pink gradient** in the hero, gradient text (`background-clip: text`), `indigo-500/600` buttons (inherited from Tailwind UI's default).
- **Inter/Roboto/system font** everywhere, with no defined type scale.
- **Default layout:** centered hero + subtitle + two buttons + a row of three equal cards with an icon above the title.
- **Glassmorphism**, 3D blobs, "aurora" backgrounds, `rounded-2xl` cards with soft shadows on everything.
- **Emojis as icons**, generic illustrations of floating people.
- **Fake content:** testimonials without real names, "10,000+ customers", invented logos, generic fictional dashboards, disguised lorem ipsum.
- Everything with the same visual weight and no clear priority per screen.

What to do:

- Pick a visual direction tied to the subject (palette, a font pairing with personality, consistent radius and spacing). If purple is the brand color, use it, but give it a job.
- Use real content or clearly mark what is placeholder. Never invent testimonials or numbers as if they were real.
- One main thing per screen. Break the three-card grid if the content does not call for three.
- Include at least one element that would only make sense for this project.

## Games

In games, "slop" is used as a judgment of effort and intention, not only of origin. Signs:

- **Generic loop** copied from a trend with no own twist (collect, upgrade, repeat), with no reason for the player to come back.
- **Visual inconsistency:** assets from different styles mixed together, wrong proportions, illogical details (hands, unreadable text on signs, objects with no function).
- **Generic text and dialogue:** cliched lore ("an ancient darkness awakens"), NPCs who all sound the same, item names with no identity.
- **Empty or unreadable world:** large spaces with no purpose, floating props, nothing guides the player.
- **Leftover placeholders:** a temporary asset nobody replaced.
- **No feedback or polish:** actions with no sound, no effect, no response.
- **Mass cloning:** many nearly identical games or levels instead of a few well thought out ones.

What to do:

- Define the core mechanic and the twist in one sentence before building.
- Keep one coherent visual and audio style; list what is still placeholder.
- Write dialogue with a character's voice, specific to that world.
- Make sure the first 60 seconds show what the game is and why it is fun.
- Prefer less content with more intention over a lot of shallow content.

## Art and images

- Illogical details (fingers, scrambled text, impossible shadows), excessive shine or a "plastic" look, generic centered composition, a style that does not match the rest of the project.
- Do not use generated imagery as if it were a real photo of something that does not exist.

## Final checklist

- [ ] Does it pass the name-swap test? (If it would fit any project, rework the generic parts.)
- [ ] Is there at least one clear, specific choice the user would recognize as theirs?
- [ ] Is any invented content passing as real? Remove it or mark it.
- [ ] Is the text free of the tells above, with varied rhythm and concrete details?
- [ ] Is the site free of the purple gradient + Inter + centered hero + three-card combo, unless that was a deliberate choice?
- [ ] Does the game have a defined mechanic/twist, a coherent style, and no forgotten placeholders?
- [ ] Is the result worth the time of the person who will consume it?