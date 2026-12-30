# Building the design system: foundations, atoms, components, screens

Read this in Phase 13 when the user wants a new system, or when you fill gaps in an existing one. It is the way the system was built on a real banking design test, from foundations up, and every rule here comes from a correction made during that work. Pair it with `design-quality.md`, which holds the contrast, type and anti slop checks the system must pass.

The order never changes. Foundations first, then atoms, then components, then screens assembled only from instances. A screen element that is not an instance of a component is a defect, not a shortcut.

## 1. Foundations

Foundations are tokens and styles. Nothing on a screen uses a raw value.

### Color

1. Two layers. A primitive palette (for example blue-100 to blue-900, gray-50 to gray-900) holds the raw values. Semantic variables point to primitives and are the only thing components use.
2. Group semantic variables by job with plain English names, the way most design systems do. Background, Text, Border, Brand, Status, plus domain groups only when the product needs them (Customer type, Validation result). Examples `bg/page`, `bg/surface`, `text/primary`, `text/secondary`, `text/on-brand`, `border/default`, `border/brand`, `brand/primary`, `brand/tint`, `status/success-fg`, `status/danger-bg`.
3. Keep the palette small. One brand color, neutrals, and the status colors the states actually need. When a color stops being used on any screen, delete the variable and its swatch. A domain flag (for example priority) can reuse the brand color with a tint and an icon instead of getting its own hue.
4. Brand colors that fail contrast as text get a darker on-surface variant for text, strokes and icons. The bright value stays for fills.
5. Swatches show the token name and the hex value only. No usage sentences such as "Brand blue, primary action" on swatches or group titles.

### Typography

1. At most two typefaces, usually one for text and one monospace for numbers, IDs and times when the domain is data heavy.
2. Save every size as a text style with its line height. Group by role, for example Display, Heading, Body, Label, Data, with names like `Heading/Medium`, `Body/Regular`, `Body/Strong`, `Label/Caption`, `Data/Body`.
3. Take line heights from the spacing scale, keep two to four sizes per section, and check every style against the contrast table and the text rules in `design-quality.md` (resize to 200%, text spacing 1.4.12).
4. The Typography section states the font and the specification per style (size, weight, line height). One sentence at most, no usage essay.

### Spacing, radius, border, elevation, grid

1. Spacing on a 4-based scale saved as variables. Radius, border width and elevation as tokens too.
2. Desktop work starts at 1440 wide on a 12-column grid, mobile at 375 on 4 columns. Document the grid in the Foundations section.

## 1b. Brand guideline

After the foundations and before the atoms, write a short brand guideline page in the design file. One page per brand (the brief may invent two publishers for a rebrand test). It holds the logo or wordmark treatment, colour roles (which token is the action colour, which is the reward colour, which are status), type, icon style and stroke, corner and depth character, tone of copy with two or three example lines, and a short do and don't list. Every choice cites the reference from the board or the requirement behind it, so the guideline is argued, not asserted. It states values and names only, not essays.

## 2. Atoms

Icons come from the user's own icon library when one exists. Alif's is a Phosphor based Figma library named "Icons Design System" with some custom icons. Find an icon with `search_design_system` (entity component), import the component set with `importComponentSetByKeyAsync`, pick the variant (reg, bold, fill) and place instances. Only draw an icon when the library has none, and label it custom. Colour comes from variables, never from the instance.

Atoms are the smallest components. They hold no other components except icons. Build them right after the foundations and bind every fill, stroke, text and radius to a token.

1. Typical atoms are Button, Icon, Input Field, Toggle, Tab, Status (text and icon), Type Icon, Divider.
2. Name with the group first, for example `Action/Button`, `Input/Field`, `Feedback/Inline Status`, `Navigation/Tab`.
3. Properties instead of copies. Text as a TEXT property (Label, Key), icons through a Show icon boolean plus an Icon instance swap, states and styles as variants (Primary, Secondary, Ghost, Danger text, Disabled, Focus, Error). Every interactive atom has a focus variant.
4. Variant property names and values are English, short and consistent across the file.
5. A ghost or text button must still look clickable, so it uses the brand text color and an icon, never plain gray text on white.
6. Dividers are Line nodes set to fill width, with the stroke bound to a border variable. Never a thin rectangle. For a vertical divider, wrap a rotated Line in a fixed 1 px wide frame so auto layout places it.

## 3. Components (only after the user picked the concepts in the wireframing round)

Alif's rule: the design system pass stops at atoms. Build this layer after the wireframing session (Phase 13b in the main skill) picks the concepts, not before, and only the components the chosen concepts need.

Components are built from atoms, grouped by job, for example Customer, Action, Input, Queue, Navigation, Feedback, or whatever groups fit the domain. Queue Row, Call Card, Customer Chip, Timer, Top Bar and Footer are typical examples.

1. Every repeated element becomes a component. If it appears twice, it is a component before it appears a third time.
2. Layout with auto layout only. To push items apart use SPACE_BETWEEN with a Left Container and a Right Container (hug, gap 12), never a spacer frame.
3. States are variants of the same component (for example Waiting, Serving, Priority, Postponed), not separate frames drawn by hand.
4. Selected and unselected states differ clearly, for example a brand stroke plus shadow on the selected one and a dimmed number on the others.
5. Secondary actions appear only when the state needs them (an Add time button only on the critical timer variant), not on every element.

## 4. Screens

1. Screens are assembled from instances. Change a color, icon or text style in the component, never on the instance.
2. After any component change, audit every instance against its main component (fills, strokes, effects, text styles, swapped icons) and reset stale overrides. Report the count, the target is zero differences. Icons swapped through a property keep a copy of their color as an override, so recheck them after an icon color changes.
3. Status and failure messages sit as text (icon, title, one line of explanation) next to their source, without a boxed warning container. Their actions go in the bottom action bar.
4. Lines separate sections, once per section. No line under every row.
5. Actions related to the primary action sit next to it in the bottom bar, so the cursor or thumb travels the shortest distance.
6. Screen names follow `Type [State]` in English, for example `Business [Failed: ID mismatch]`.

## 5. File structure

1. Pages: Cover, Design System, Screens, Graveyard. Copy screens into Graveyard before a big change.
2. The Design System page has a gray Foundations section holding white Color and Typography sections, then a gray Components section holding one white section per group.
3. Each component sits in a card with a preview on top, the name, a one-line English description and its variant list. Descriptions are short and plain, like any public design system, never long explanations of why a color exists.

## 6. Done checklist for the system

1. Primitive and semantic layers exist, components use semantic variables only, unused variables are deleted.
2. Text styles cover every size used, with line heights, at most two typefaces.
3. Contrast table passes for every text token on every surface, plus 3:1 for borders, focus rings and meaningful icons.
4. Every atom has its states, a focus variant and English property names.
5. Every button on every screen is an instance of the Button atom, with zero fill, stroke or effect overrides.
6. No spacer frames, no rectangle dividers, no boxed warnings, no line on every row.
7. Every screen element resolves to an instance, and the instance audit reports zero differences.
