---
name: animated-website
description: Build a production-ready animated landing page as one self-contained HTML file. Scroll reveals, parallax depth, hover states, a real type and color system, plus reduced-motion and performance guardrails. Trigger on "build me a landing page", "animated website", "marketing page for", "product page with animation", "scroll animation site", "one-page site", "landing page with motion", or any request for a polished web page where the motion is part of the pitch.
---

# Animated Landing Page

For builds, deliver one `.html` file that opens with a double click. Keep all styles and scripts inline. Make no external requests at runtime. Start with system fonts. Embed a required brand face as a base64 `@font-face` so it works offline.

## Step 1. Get four answers

Ask all four in one message. Don't start building until you have them.

1. Who lands on this page, and what do they already believe about the problem?
2. What is the one action the page has to produce, and what URL does it point at?
3. What single sentence would make that person take the action?
4. Which brand name, colors, logo or local photos should the page use?

If the answer is "you pick", pick. Then state your picks in one line before you write code, so the user can correct you cheaply.

## Step 2. Choose the story and its movement

Run these checks before composing a new design, redesign or review. Make one distinctive choice drawn from the subject. For a folding map, let one fold open to reveal the route. Keep the route legible in the still version.

- **First view.** Lead with the offer, a clear action and the material that explains it. Skip the pill above the headline, repeated eyebrow labels, decorative section numbers and little dots between words. Number steps only when their order matters.
- **Voice and type.** Set the headline in a face that fits the language and brand. Avoid default Instrument Serif and one italic word for effect. Trade clipped two-word slogans and filler like `quiet` or `real` for a sentence that explains what the visitor gets.
- **Art direction.** Take color and texture from the subject. Avoid a cream canvas by habit, blurred hero glows, sparkle icons and decorative dithering. A visible fold already explains how the map moves.
- **Flow.** Keep a continuous reading path. Show the mechanism in context instead of boxing every benefit, adding colored left borders or repeating three matching icon cards across a row.
- **Action and motion.** Give buttons clear verbs and reserve arrows for directional actions. Replace pulsing green dots with a verified status in words. Keep sections visible instead of fading each one in on scroll. Concentrate motion on the chosen moment.
- **Proof.** Use supplied, authorized evidence for claims, prices, quotes, logos and statistics. Omit unsupported modules. Never invent numbers, testimonials or availability.

Document any exception and its specific basis in the brief, language, function, evidence or accessibility. Truthfulness still applies. Judge what visitors see and experience. These checks neither ban words in source nor establish authorship.

Plan five to eight modules from hook through proof, benefits, mechanism, offer and genuine objections. Drop any module that lacks evidence. Repeat the same action at the close. Keep contact, legal and social links compact in the footer.

## Motion doctrine

1. **Animate `transform` and `opacity` only.** Keep layout properties such as `height` fixed during movement to avoid repeated layout work.
2. **Three motion ideas, maximum.** Use only those that clarify the story or an interaction. A single movement can carry the page.
3. **Entrances fire once.** Unobserve the element after it reveals. Leave it visible on the return scroll.
4. **Respect `prefers-reduced-motion: reduce`.** Under that query, every entrance collapses to its final state instantly, parallax layers freeze, and counters print their final number. Check that the still version shows every essential detail.
5. **Nothing important waits on motion.** Put an inline script in `<head>` that adds a `js` class to `<html>`, and scope every hidden-until-revealed rule to `.js`. If the script never runs, the page is simply a static page that reads correctly.

## The motion kit

Choose a primitive only when the story calls for it.

**Reveal on enter.** For a meaningful reveal, use one shared `IntersectionObserver` with a 0.15 threshold and a bottom root margin of -10%. Add a class once and unobserve. Keep headings and actions visible throughout.

**Stagger.** For an ordered process, delay successive parts with `calc(var(--i) * 70ms)`. Cap the index at 6. Leave unrelated items still.

**Parallax depth.** Prefer CSS scroll-driven animation (`animation-timeline: view()`) and let unsupported browsers show the static layout. If you need a JS fallback, use one `requestAnimationFrame` loop that writes one transform per frame, never a handler per element. Two layers maximum, 80px of travel maximum.

**Counters.** Show the verified value immediately. For changing data, update from the source and reserve width with `font-variant-numeric: tabular-nums`.

**Hover.** 150ms, `translateY(-2px)` plus one shadow step. Wrap it in `@media (hover: hover)` so touch devices don't get stuck in a hover state. Never put information in a hover-only state.

**Sticky moments.** Use `position: sticky` for pinned headlines and section headers. Never hijack the scrollbar with a JS scroll lock.

**Background.** Keep it still unless movement conveys depth or direction needed to understand the subject.

## Design constraints

- **Type.** Two families maximum. Hero at `clamp(2.5rem, 6vw, 4.5rem)`, body at 16px to 18px, line height 1.6, measure capped at 60ch to 72ch.
- **Color.** One brand color, one accent, one neutral ramp of four steps. Everything else is the neutral at reduced opacity. Define all of it as custom properties in `:root`.
- **Space.** An 8px base scale, and section padding at `clamp(4rem, 10vw, 8rem)`. Vertical rhythm is what separates expensive from generic.
- **Radius and shadow.** One radius token, two shadow steps. Not three, not per-component.
- **Contrast.** Body text at 4.5:1 or better against its background, button labels at 4.5:1 against their fill. Check the light gray subheads specifically, that's where it usually fails.
- **Mobile first.** Write the small layout, then add one breakpoint at 768px and at most one more at 1100px.

## Build order

1. Define color, type scale, spacing, radius, shadow and easing tokens in `:root`.
2. Read the supplied copy in unstyled semantic HTML. Make the offer and action clear before styling.
3. Layout and typography. The page should already look good, completely still.
4. Color, depth, imagery.
5. Motion, last.
6. Cut any section or effect that distracts from the chosen action.

## Ship gate

Open the rendered page at 360px and desktop width. Repeat all Step 2 checks on load, during scroll, after the key movement and with reduced motion. Follow the action with touch and keyboard. Fix failures, then replay the same path and recheck. For review only, report the affected frame, correction and retest steps without editing or generating a file. If you cannot render it, mark visual checks unverified.

- Opens from `file://` with the network off, and nothing is missing.
- Readable and clickable with JavaScript disabled.
- Under `prefers-reduced-motion: reduce`, the page is still and still looks deliberate.
- At 360px wide, nothing overflows sideways.
- Tab reaches every link and button, and the focus ring is visible on all of them.
- No layout shift as sections reveal, since reveals use `transform` only.
- One primary action, worded identically in the hook and the close.
- Zero lorem ipsum, zero invented customers, zero fake logos.

## Output

For a build, write `landing-<slug>.html` in the working directory. Report only the file path, the motion choices and their verification status, and the one element you would A/B test first.
