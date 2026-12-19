# Design quality rules

Apply these rules in Phases 13 to 15, to the design system, every screen, every flow and the deck.
Every rule is a check that passes or fails, not decoration, so report the result instead of claiming it.

## 1. WCAG 2.2 AA checks

Level A criteria are included because AA conformance requires them.
Verify in Figma with a contrast plugin, the Variables panel and the prototype, or with the equivalent tools in whatever design tool is in use.

### Color and contrast

1. Text contrast (1.4.3, AA). Body text reaches 4.5:1 against its background. Large text reaches 3:1. Large means at least 24px regular or about 19px bold.
2. Build a contrast table in Phase 13. List every text token against every surface token it can sit on, with the ratio and pass or fail. Screens may only use pairs that pass.
3. Compute the ratio, do not eyeball it. Ratio is (L1 + 0.05) / (L2 + 0.05), where L is relative luminance of the lighter and darker color.
4. Brand colors that fail as text get a darker "on-surface" variant for text and icons. Keep the bright brand value for fills and large shapes only.
5. Light and yellow brand colors carry dark text. White on #FFD600 is 1.41:1 and fails. #292929 on #FFD600 is 10.3:1 and passes.
6. Check mid-tone brand fills with white labels before using them on buttons. White on #FF045F is 3.86:1, which fails for a 16px label. White on #1919A1 is 12.39:1 and passes.
7. Gray text is the usual failure. #757575 on white passes at 4.61:1. #9B9B9B on white fails at 2.78:1, so it cannot carry placeholder or helper text.
8. Non-text contrast (1.4.11, AA). Input borders, checkbox outlines, toggle tracks, focus rings, chart lines and meaningful icons reach 3:1 against what is next to them.
9. Disabled controls are exempt from contrast, but they still need a second cue such as an icon, label or cursor change so nobody mistakes them for broken.
10. Text on photos is tested on the lightest area of the photo. Add a scrim or gradient overlay until it passes.
11. Use of color (1.4.1, A). Color is never the only signal. Errors get an icon and text, links in body copy get an underline, chart series get labels or patterns, status gets a word.
12. Dark mode gets its own contrast table. Do not assume the light mode pairs carry over.

### Text, zoom and reflow

1. Resize text (1.4.4, AA). Text scales to 200% without clipping or overlap. Build text containers with hug or auto height, never fixed height.
2. Reflow (1.4.10, AA). Content works at 320 CSS px wide without horizontal scrolling, except for maps, data tables and similar two-dimensional content. Draw the narrowest supported width.
3. Text spacing (1.4.12, AA). Layouts survive line height 1.5x, paragraph spacing 2x, letter spacing 0.12em and word spacing 0.16em. Leave room in buttons, chips and table cells for this.
4. Do not use images of text for anything a user must read (1.4.5, AA). Logos are the exception.
5. Typography for readability. WCAG sets no minimum font size, so hold a practical floor. Body text 16px on web and mobile content, 14px only for dense desktop tools, captions and labels no smaller than 12px, line height around 1.4 to 1.5 for body. Every text style passes the contrast table at its size, and a size only counts as large text (3:1) at 24px regular or about 19px bold.

### Structure and labels

1. Info and relationships (1.3.1, A). Headings, lists, tables, groups and form labels are real structure that a developer can map to semantic markup. Annotate heading levels on each screen.
2. Headings and labels (2.4.6, AA). Every heading says what the section contains and every label says what the field needs.
3. Labels or instructions (3.3.2, A). Every input has a visible label above or beside it. Placeholder text is never the only label because it disappears on typing.
4. Label in name (2.5.3, A). When a button has visible text, its accessible name contains that text. An icon button gets a written name in the annotation.

### Focus and interaction

1. Focus visible (2.4.7, AA). Every interactive component has a focus state as a variant. Use a ring of at least 2px with 3:1 contrast.
2. Focus not obscured (2.4.11, AA). Sticky headers, bottom bars, cookie banners and bottom sheets never fully cover the focused element.
3. Target size (2.5.8, AA). Targets are at least 24 by 24 CSS px, or spaced so a 24px circle on each does not overlap a neighbor. Design to 44 by 44 for touch.
4. Content on hover or focus (1.4.13, AA). Tooltips and popovers can be dismissed without moving focus, can be hovered without vanishing, and stay until dismissed.
5. Keyboard path. Annotate the tab order on forms, dialogs and bottom sheets, and say where focus goes when a dialog opens and closes.

### Forms, errors and authentication

1. Error identification (3.3.1, A). The field in error is marked with text and an icon, not only a red border.
2. Error suggestion (3.3.3, AA). Error copy says what went wrong and how to fix it. "Enter a date after 1 Jan 2025" passes. "Invalid input" fails.
3. Redundant entry (3.3.7, A). Information already given in the same process is prefilled or selectable, for example "Billing address same as shipping".
4. Accessible authentication (3.3.8, AA). Login never depends on a memory or puzzle test without an alternative. Allow paste and password managers, and offer passkeys, magic links or one-time codes.
5. Draw every input state as a variant. Default, hover, focused, filled, disabled, error and read-only.

### Time and motion

1. Timing adjustable (2.2.1, A). Any session or task time limit warns the user first and lets them extend it with one simple action, or it can be turned off.
2. Pause, stop, hide (2.2.2, A). Carousels and auto-moving content that runs longer than 5 seconds have a visible pause control.
3. Three flashes (2.3.1, A). Nothing flashes more than three times in any one second.
4. Reduced motion. Every animation has a reduced-motion version, usually a fade or an instant change. Parallax, large slides and looping motion turn off when the user asks for less motion.

## 2. Laws of UX, as design decisions

Each law is a rule plus the place in a screen where it usually breaks.

### Perception

1. Aesthetic-Usability Effect. Polish makes people forgive problems, so test with users before trusting praise for a pretty screen. It bites in stakeholder reviews and first impressions.
2. Law of Proximity. Space inside a group is clearly smaller than space between groups. It bites on form labels that sit closer to the field above than their own field.
3. Law of Common Region. Use a shared background or card to group items only when spacing alone does not read. It bites on filter panels and settings lists.
4. Law of Similarity. Things that work the same look the same, and things that work differently look different. It bites when a link and a static label share one style.
5. Law of Uniform Connectedness. Lines and connectors group items more strongly than color does. It bites in steppers, timelines and comparison tables.
6. Law of Pragnanz. Use simple, closed shapes and plain icons, since people read complex shapes as the simplest form they can. It bites in custom icons and illustrations.
7. Von Restorff Effect. Only one thing per view stands out, and it is the thing the user should act on. It bites when badges, promos and the primary button all compete.
8. Selective Attention. People ignore anything that looks like an ad or banner. Never put critical information in a banner-shaped box.

### Decision

1. Hick's Law. Decision time grows with the number and complexity of choices. Cut options at the point of decision such as checkout, plan choice and onboarding.
2. Choice Overload. Too many similar options stall people. Show a short list with a clear default and put the rest behind "See all" or search.
3. Jakob's Law. Users expect your product to work like the ones they already use. Keep standard patterns for navigation, cart, search and settings unless research says otherwise.
4. Mental Model. Match the words, units and steps the user already has in their head. It bites in domain products where internal jargon leaks into labels.
5. Occam's Razor. Among designs that do the job, pick the one with fewer elements. Remove before adding.
6. Tesler's Law. Some complexity cannot be removed, only moved. Move it to the system through smart defaults and prefills, never onto the user.
7. Pareto Principle. Most use comes from a small set of features. Give those the prime positions and push the rest down.
8. Postel's Law. Accept input in many formats and output it in one. Phone numbers, dates and card numbers accept spaces and dashes without an error.

### Memory

1. Miller's Law and Working Memory. People hold only a few items at a time. Never make a user remember a code, a price or an earlier choice across screens. Keep it visible.
2. Chunking. Break long content into labeled groups and long numbers into parts, for example card numbers in groups of four.
3. Cognitive Load. Every extra element costs attention. Remove decoration and secondary data from task screens.
4. Serial Position Effect. People remember the first and last items best. Put key navigation at the ends of a tab bar and key facts at the start and end of a list.
5. Peak-End Rule. People judge an experience by its best or worst moment and its end. Design the success screen and the worst failure state with the same care as the main flow.
6. Zeigarnik Effect. Unfinished tasks stay on people's minds. Show saved progress and a clear "Continue" entry, but never use fake incompleteness to pull people back.

### Effort

1. Fitts's Law. Time to hit a target depends on its size and distance. Primary actions are large and close to the thumb. Destructive actions are kept apart from frequent ones.
2. Doherty Threshold. Feedback inside 400ms keeps people engaged. Every action gets an instant visual response, and anything slower gets a loading, skeleton or progress state.
3. Goal-Gradient Effect. Effort rises as the finish gets closer. Show step progress in multi-step forms and start the bar on real progress, not invented progress.
4. Flow. Match challenge to skill and remove interruptions. No modal, survey or upsell interrupts a task the user is in the middle of.
5. Parkinson's Law. Tasks expand to the time allowed. Autofill, defaults and one-tap options shorten checkout and sign-up.
6. Paradox of the Active User. People skip manuals and tours and start using the product. Teach inside the flow with inline hints and good empty states, not with a long tutorial.

## 3. From the Design Thinker material

Each rule names its source course in parentheses.

### System before screens

1. Write three design principles before any visual work. Derive each from a value proposition, then a brand attitude, then the feeling for the user. A principle that cannot reject an option is too vague (Menjadi UI Designer).
2. Order the work as brief, brand, principles, then color, type and spacing, then screens (Menjadi UI Designer, Modul Belajar UX).
3. Build the foundation layer first. Color, typography, grid, spacing, radius, shadow and border, all named as tokens from day one (Belajar Design System Vol 1).
4. Separate the global palette from semantic colors. Components use semantic tokens such as text default, text error, border active and button primary text, never raw palette values (Belajar Design System Vol 1).
5. Name shades in a fixed scale, for example rose-darker, rose-dark, rose-base, rose-light, rose-lighter. Make five or more shades per color by changing lightness (Belajar Design System Vol 1).
6. Derive system state colors (positive, negative, warning, neutral) from the primary and secondary families so they belong to the brand (Menjadi UI Designer).
7. Name spacing tokens in one scheme, numeric, multiples such as X1 and X2, or sizes from xs to lg. Document it so developers use the same tokens (Mendesain User Interface Vol 1).
8. Expect tokens to change during the first screens. That is normal. Update the token, not the instance (Belajar Design System Vol 1).

### Color

1. Apply 60:30:10. About 60% neutral or dominant color, 30% secondary, 10% accent. If the accent is everywhere, the call to action loses focus (Menjadi UI Designer, Mendesain User Interface Vol 1).
2. Treat 60:30:10 as a reference, not a law. It limits color range and depends on context (Mendesain User Interface Vol 1).
3. Start from one base color with a brand reason. For apps, prefer simple schemes (monochromatic, analogous, split-complementary). Triadic and tetradic need one clearly dominant primary or the brand blurs (Menjadi UI Designer).
4. Keep primary colors to three at most (Modul Belajar UX).
5. Avoid pure black for text, neutrals and shadows. Use a dark gray such as #292929. In dark mode avoid pure black and bright white (Menjadi UI Designer).
6. Check every text and background pair for contrast before it enters the library. Normal text 4.5:1, large text 3:1 (Mendesain User Interface Vol 1).
7. Gradients use neighboring hues or one hue at different opacities, with one consistent angle and a reason to exist (Menjadi UI Designer).
8. Check color meaning for the audience's culture before assigning it to negative or positive states (Mendesain User Interface Vol 1).

### Layout, spacing and grid

1. Use a spacing scale in multiples of 4. 4, 8, 12, 16, 20, 24, 28, 32, 36, 40, then larger as needed. No odd values outside the scale (Menjadi UI Designer, Belajar Design System Vol 1).
2. Do not use values like 5 or 7 as a spacing base. Choose numbers that divide cleanly (Mendesain User Interface Vol 1).
3. Align text spacing to type metrics. Top spacing to cap height or x-height, bottom spacing to the baseline, applied the same way everywhere (Menjadi UI Designer).
4. Mobile grid at 375 wide is 4 columns, 16 margin, 16 gutter, with an 8 baseline for vertical rhythm (Menjadi UI Designer).
5. Web grid is 12 columns. If unsure of width, start at 1440 (Menjadi UI Designer).
6. Map the thumb zone. Primary actions sit in the easy green zone, rare or risky actions in the hard red zone (Menjadi UI Designer).
7. Use proximity and common region before adding dividers or extra cards. Spacing is often enough (Menjadi UI Designer, Pinter Design Principle).
8. Use continuity for horizontal lists. A card cut off at the screen edge tells users the row scrolls (Menjadi UI Designer).

### Typography

1. Use at most two typefaces in a project. Drop fancy typefaces, readability comes first (Menjadi UI Designer).
2. Use two to four font sizes per screen or section, as few as possible (Menjadi UI Designer).
3. Define a type scale with paired line heights and save it as text styles. The course mobile scale is 12/16, 14/20, 16/20, 18/24, 20/28, 24/32, 30/36, 36/40 (Menjadi UI Designer).
4. Take line height values from the spacing scale so text and layout share one grid (Menjadi UI Designer).
5. On conversion pages, content text is at least 16px, with line spacing around 1.5 times the font size (Conversion Design Process Vol 1).
6. Use display or decorative fonts only for short headlines, never for body text (Conversion Design Process Vol 1).

### Visual hierarchy and anchor

1. Give each screen one focal point, the thing you want users to see and do (Menjadi UI Designer).
2. Build hierarchy with size, color, contrast, position and white space. If everything is loud, nothing stands out (Conversion Design Process Vol 1, Pinter Design Principle).
3. Make the CTA large enough, in a contrasting color, with white space around it, in a strategic position (Conversion Design Process Vol 1).
4. Put the main visual anchor where it is visible without much scrolling, and test that users actually look at it first (Pinter Design Principle).
5. Do not overuse typeface changes to create hierarchy. Reserve them for the most important elements (Pinter Design Principle).
6. Use real content, never lorem ipsum. Real content shows whether the design survives long names, big numbers and empty states (Menjadi UI Designer, Modul Belajar UX).

### Icons, images and shadow

1. Use one icon pack for the whole product. Keep icons simple, inside a fixed bounding box such as 24 by 24, with stroke weight matched to the font weight next to them (Menjadi UI Designer).
2. Line icons may switch to filled icons for the selected state (Menjadi UI Designer).
3. Use photos, not illustrations, for real products such as phones, vehicles or property (Menjadi UI Designer).
4. Keep one illustration style and one photo style across the product. Avoid generic stock photos (Menjadi UI Designer).
5. Images support text, they do not replace it (Pinter Design Principle).
6. Soft drop shadow formula. X 0, Y about 14 to 34, blur about Y plus 10, opacity 5% to 20%, never pure black (Menjadi UI Designer).
7. Every border, divider, gradient, shadow, icon and corner radius needs a stated reason. Corner radius is chosen on purpose and kept consistent (Menjadi UI Designer).

### Components and states

1. Navigation shows five items or fewer, each with active, inactive and feedback states (Menjadi UI Designer).
2. Buttons, inputs, checkboxes and radio buttons share consistent heights (Menjadi UI Designer).
3. Every component has a naming convention and documented states (Menjadi UI Designer).
4. Specify each microinteraction by trigger, rules, feedback, and loops and modes. If it has no purpose, delete it (Menjadi UI Designer).
5. Microinteractions are subtle, consistent across the same component, well timed, clear in feedback, and used only on important elements (Conversion Design Process Vol 1).

### Bottom sheets and onboarding

1. Use a bottom sheet for extra info, settings, contextual actions, short multi-step tasks, light notices, and confirmations or success messages (Bedah Bottom Sheet).
2. A sheet opens without lag, keeps its text short, has its own visual hierarchy, and works with keyboard and screen reader (Bedah Bottom Sheet).
3. A sheet never appears abruptly or aggressively, and its animation stays soft and coordinated (Bedah Bottom Sheet).
4. Onboarding gets users to the magic moment, the point where they feel the product's value. Do not load it with information or tasks (How to Design Onboarding).
5. Each onboarding screen has a trigger part, a visual plus one line of value, and an action part, the buttons plus legal text (How to Design Onboarding).
6. Onboarding visuals tell the value, stay simple, and get tested and iterated (How to Design Onboarding).

### Conversion, used honestly

1. Set one conversion goal per page or flow, written as a SMART goal, before designing (Conversion Design Process Vol 1).
2. Put the primary CTA and key information above the fold. On product pages, image and price sit above the fold (Conversion Design Process Vol 1).
3. Use the F-pattern for text-heavy pages and the Z-pattern for simple landing pages with the CTA at the end of the Z (Conversion Design Process Vol 1).
4. Remove navigation and side content from checkout. In one case study, removing the menu icon at checkout raised sales 20% (Conversion Design Process Vol 1).
5. Landing page order is hero, features or benefits, social proof, pricing, secondary CTA, supporting content, then FAQ, contact and footer (Step by Step Struktur Informasi Landing Page).
6. Hero holds minimal navigation, a short benefit headline, a value proposition, one primary CTA and a relevant visual (Step by Step Struktur Informasi Landing Page).
7. Place social proof where doubt appears. Under the hero, mid product page, at checkout, and on the most chosen pricing plan (Conversion Design Process Vol 1).
8. Social proof is authentic. Never invent testimonials, ratings, user counts or logos (Conversion Design Process Vol 1, Pinter Design Principle).
9. Testimonials show a concrete result, a name, a photo and a role (Conversion Design Process Vol 1).
10. A/B test one element at a time, with a written hypothesis and a large enough sample (Conversion Design Process Vol 1).
11. When offering choices, explain each one, for example why one option is cheaper. Choice with explanation gives a feeling of control (Cara Uber Improve Experience).

### Persuasion with ethical limits

1. Scarcity only with true numbers. Real stock, real seat limits, real deadlines, and not on every screen (Pinter Design Principle).
2. Struck-through prices only when the original price was actually charged (Pinter Design Principle).
3. Use loss aversion to protect users. Destructive actions show the concrete consequence and offer a way out, such as Save draft, Undo or Download first (Pinter Design Principle).
4. Use positive framing for success moments. Never frame the user's decline option as shameful (Pinter Design Principle, Dark Patterns).
5. Limit visible options and give filters and categories to narrow the rest. Remember that hiding options can lose the user who needed them (Pinter Design Principle).
6. At a dead end, offer one helping action, like Netflix "Play Something", to reduce the burden of choosing (Beyond Aesthetics).

### Dark patterns to never use

1. Sneaking. No hidden costs revealed at payment, no items added to the basket without consent, no unannounced charges for invites or seats, no hidden cancellation fees. Show the full price from the start (Dark Patterns).
2. Misdirection. No confirmshaming copy such as "No thanks, I hate free money". No pre-checked boxes for paid or recurring options. No hidden "continue without" option. No important terms in tiny low-contrast text (Dark Patterns).
3. Obstruction. No roach motel. Cancelling takes no more steps than signing up and happens in the product, not by phone. Privacy settings are as easy to reach as "Accept" (Dark Patterns).
4. Run the three warning signs on every flow. Does it exploit what the user does not know? Will they feel trapped? Is important information hidden? Any yes is a fail (Dark Patterns).
5. Apply transparency, accessibility and empathy, and make sure every consent is given with full knowledge (Dark Patterns).

### Behavior and audit

1. Design for B=MAP. A behavior happens when motivation, ability and a prompt meet. For each key action, name what motivates it, what makes it easy, and what prompts it (Bukan UI-UX Designer Biasa).
2. For a new feature, fill Task, Desired Behavior (objective plus observable signal), Find Out (principles for M, A and P), then Design (Bukan UI-UX Designer Biasa).
3. To fix an existing design, add a step that names the problem and the psychological "trouble maker" behind it, often cognitive load or the Zeigarnik effect (Bukan UI-UX Designer Biasa).
4. Audit with Jobs To Be Done. Write "When ..., I want to ..., so I can ...", walk the task step by step in the product, and log each moment of doubt (Framework Design Audit).
5. Check that every label matches what it opens. Fix mismatches by clarifying the message, aligning expectations and asking users for feedback (Framework Design Audit).
6. Add game elements only to serve a measurable goal. Without one they become gimmicks (The Power of Play).
7. Check that the need the user has is the need you ship. A polished answer to the wrong need still fails (Product Thinking for UI-UX).

### Beyond aesthetics

1. The question in every review is "does this help?", not "is this pretty?" A beautiful UI that confuses users loses them, as the Friendster redesign showed (TDT Magazine, UI Bagus Bukan Jaminan).
2. Design shapes emotion. Decide the feeling each key moment should leave, such as success, payment or achievement, and support it with copy and visuals (Beyond Aesthetics).
3. Validate before building. Three days of user testing can save three weeks of development (Beyond Aesthetics).
4. Self-review against the four common UI mistakes, overcrowding, too many fonts, clashing colors and weak contrast (Mendesain User Interface Vol 1).
5. Follow trends only while readability, navigation, white space and speed survive (Step by Step Struktur Informasi Landing Page).

## 4. Anti AI slop checklist

Each item is a fail if found in the file.

1. Badges, pills or chips without meaning. A badge must carry a status someone acts on or a real distinction such as "Recommended". No pills for eyebrow tags, durations, numbers, font names or checkmarks.
2. Random accent colors. One brand accent plus at most one supporting emphasis color, plus semantic status colors. Every color on screen maps to a token with a job.
3. Gradients, glows, glass, blur and noise with no reason. Remove any that fail the one-line "why does this exist" test.
4. Generic placeholder copy. No "Lorem ipsum", "John Doe", "Feature one", "Unlock your potential" or "Seamless experience". Use domain-real content.
5. Fake data shown as real. Invented metrics, testimonials, logos, ratings or user counts. Sample data is marked as sample.
6. Emoji used as icons. Use one real icon library at one stroke weight.
7. Everything centered. Center only short hero blocks and empty states. Body text, forms and lists align left on the grid.
8. Radii, spacing, font sizes or shadows outside the tokens. No 13px gaps or 7px radii.
9. More than one primary button per view. The second action becomes secondary or a text button.
10. Cards inside cards, or a card around everything. Use spacing first.
11. Icon in a colored circle above every heading. Decorative icon stacks add noise, not meaning.
12. Uniform three-column feature grids with identical weight for every item, when the content has a clear priority.
13. Oversized hero type with nothing to say. The headline names a concrete benefit.
14. Vague button labels such as "Submit", "Click here" or "Learn more" when a specific verb fits, such as "Create invoice".
15. Status shown by color alone, or more status colors than there are states.
16. Shadows on every element. Use the defined elevation styles, and only where elevation means something.
17. Decorative stock or 3D illustrations that explain nothing.
18. Copy with em dashes, buzzwords, or uppercase dot-chained tags. Plain sentences only.
19. Happy path only. Missing empty, loading, error and edge states.
20. Mixed icon styles, mixed illustration styles, or more than two typefaces.
21. Boxed warning containers. A failure or warning is text with an icon next to its source, and its actions sit in the action bar, not inside a colored box.
22. Lines under every row. A line separates sections, once per section.
23. Usage essays in the design system. Swatches and text styles show name and value, components get one short English line, not paragraphs about why a color exists.

## 5. Gate before handoff

Run every item, then report each as passed, fixed or not checked, with the reason. A report with nothing in "not checked" needs a second look.

1. Contrast table. Every text and surface token pair with its ratio, plus every non-text component at 3:1. Fails are fixed or listed.
2. Rendered contrast audit. The token table is not enough, because icons, overrides and hard-coded colors slip past it. After any color change, walk every visible text and icon node on every screen, component and slide (instances included), compute its color against the background it actually sits on, and fix every fail at the main component. A white icon left inside a yellow button is the typical miss.
3. Brand color check. Each brand color marked as safe for text, or given a darker on-surface variant.
4. Color independence. Every status, error, link and chart readable without color.
5. Target sizes. Every tappable element is at least 24 by 24, with touch targets designed to 44 by 44. List any exceptions.
6. Focus. Every interactive component has a focus variant. Sticky bars and sheets do not cover focus. Tab order annotated on forms and dialogs.
7. States. Each screen shows the states that apply, among loading, empty, error, offline, processing, blocked, failed, success and narrowest width.
8. Input states. Every field has default, focused, filled, disabled and error variants, and a visible label.
9. Error copy. Every error says what happened and how to fix it, next to the field, with text and icon.
10. Reflow and zoom. Narrowest width drawn, text containers grow at 200%, no fixed-height text boxes.
11. Motion. Every animation has a purpose and a reduced-motion version. No flashing. Auto-moving content can be paused.
12. Time limits and authentication. Any timeout can be extended. Login allows paste, password managers or a no-memory option.
13. Laws of UX per screen. Name the one focal point (Von Restorff), the number of choices at the decision point (Hick's), the primary action position (Fitts's) and the feedback timing (Doherty).
14. Hierarchy. Squint or blur test passes, one primary button per view, two to four font sizes per section.
15. Tokens. No raw values. Every color, space, radius, type style and shadow resolves to a token. Instances carry no stale overrides.
16. Grid and spacing. Layouts sit on the defined grid, spacing uses the 4-based scale, and inside-group gaps are smaller than between-group gaps.
17. 60:30:10 check. The accent is reserved for the action and the key emphasis, not spread across the screen.
18. Dark pattern check. No sneaking, misdirection or obstruction. Decline options are neutral and as visible as accept. Cancel is as easy as sign-up. Prices are complete from the first view.
19. Persuasion honesty. Every scarcity number, timer, strike price, rating and testimonial is real and sourced, or removed.
20. Content. No lorem ipsum, no placeholder names, no invented facts. Sample data labeled.
21. Anti slop pass. Section 4 run on every screen and slide, with the count of decorative badges, glows and extra accent colors at zero.
22. Purpose check. Each screen answers "does this help the user finish the job?" in one line, tied to its requirement.
23. Deck check in Phase 15. Slides reuse the product tokens, pass the same contrast table, and carry no em dashes, dash bullets or buzzword tags.
