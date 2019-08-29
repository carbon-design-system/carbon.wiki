Projects for October release **grouped by primary discipline**, ranked by importance.

`Support` is ongoing. Carbon team will staff the projects fully for their best delivery, not try to spread out all the team across all the projects!

~Strikethrough~ text is *not* in scope for the October release, but is listed as reference for longer term roadmap of these projects.

### 1. `Community contribution`

#### Squad

- Chris (lead)
- Jeannie, Ale, Josefina, Josh

#### Scope of work

- Frontload alignment while CC in town
- Interviews throughout release
- Operational CLA (done done)
- Alignment, validation, technical point of view, but no action

### 2. `Support`?

#### Squad

- **1 dev**
- **1 design**

#### Scope of work

- Support is intended to fix things that are _broken_, i.e. bugs. This includes triage of these bugs based on their severity and importance.
- **Outcome: audit of inbound questions identifying opportunities for better documentation.**
- Support does not prioritize:
  - Feature requests
  - Expanded functionality or change request to existing functionality
  - "How to use" Carbon requests
- Support will provide responses to incoming requests, pull requests, and give information on where these pieces of work will fall within our release roadmap

# Development-driven projects

### 1. `Theming`

#### Squad

- Josh (lead)
- **Many devs**
- **1 designer (consult)**

#### Scope of work

An extension of [RFC 3705](https://github.com/carbon-design-system/carbon/pull/3705), prototype theming approaches (CSS custom properties, Sass zones, Sass component tokens) to determine theming technical strategy which could include:

- Consolidate theming Sass map
- Create component entrypoint public mixins
- Isolate component functions, mixins, variables,
- Use CSS variables
- Create new icon tokens
- Create new shape tokens
- Emit CSS variables in build
- Update GitHub documentation
- Update website documentation
- UI Shell theming (maybe, check with dotcom team)
- ~Blog about new theming capabilities~
- ~Update theme sandbox / merge theme sandbox into website~
- ~Address overuse of high-contrast moments in product UI~

### 2. `Accessibility`

#### Squad

- D.A. (lead)
- **Many devs**
- **1 designer (visual and UX review with IBMa)**

#### Scope of work

- 2.0 violations ❌
  - ~30 identified violations that also make progress towards 2.1 compliance
- ~2.1 compliance planning 🌳~
  - ~Focus styles~
  - ~Color palette~
  - ~Non-text contrast~
  - ~Evaluate a11y efficacy of 3rd party libraries~
  - ~How have other Design systems updated?~
- Accessibility documentation 📚
  - Per component
  - ~Patterns (forms, navigation, etc)~
  - ~In Storybook~
- ~[IBMa Carbon Copy birthday cake blocking issues](https://github.com/carbon-design-system/carbon/milestone/17) 🎂~
- ~Testing 📋~
  - ~[Defining our manual/AAT testing strategy](https://www.w3.org/TR/act-rules-format/)~
  - How do we report our accessibility issues to our users?
  - ~AAT strategy~
- ~Tooling/helpers/mixins 🛠~
  - ~Focus style helpers~
  - ~Accessibility Announcer component for `aria-live` regions~
  - ~Visually hidden helpers (assistive vs hidden visually)~
  - ~Layout helper~
  - ~"Dev time" accessibility warnings~
  - ~Screen reader accessible code-snippet~
- ~A11y Hackathon planning 🎉~

### 3. `Brand/Website`

#### Squad

- **2 devs**

#### Scope of work

- Website issues/bugs/enhancements
- Ability to control table column width on websites
- Spacing adjustments for all websites (spacing audit continuation)
- IDL
  - Homepage card mobile ordering
- Video
  - Can't use Vimeo/YouTube etc. on websites, does not work in China, a11y concerns
  - Talk to Conrad about designs/technical requirements
  - Determine where does this live: core Carbon? Digital?
- Pictograms
  - Tooling
  - Website
- Search
  - Implement search other than Aloglia that will work across any of our websites.
- Display content only if behind IBM firewall/login
  - Research how to have internal-only content on the Carbon website
  - Research how to pull content from internal/enterprise repo or package

# Content/design-driven projects

### 1. `Website`

#### Squad

- Anna
- Connor
- Lauren
- Jan
- Jeannie
- Jillian
- Shixie
- Tyler
- **1 dev needed to assist charts pages, grid examples**

#### Scope of work

- Content website content audit and strategy (Jan)
- Triage Patterns by quality and importance (Tyler, Jan, Jeannie)
- Patterns status overview (cupcake version) (Tyler)
- Cloud Integrations Patterns up on site (Connor)
- ~Axure tool page up on site (Connor)~
- Charts pages up on site (Shixie, content via Connor, illustration via Jeannie, dev via ___)
- Comparative usage guidance audits (Jillian)
- Layout guidance about grid (Jeannie, dev via ___)
- Theme switcher component display window (maybe variant switches) (dev effort defererd) (Anna leads, Lauren support)

### 2. `Tooling`

#### Squad

- Anna
- Lauren
- Shixie

#### Scope of work

- Palette updates (Shixie)
- IDL kit
  - Completion / clean-up of any bugs from plugin (Lauren, Anna)
  - Add pictograms when ready from dev

- Carbon kit get library swap from the new IDL and library kits (Lauren leads, Anna support)(Jillian to learn structure of kits)

### 3. `Components`

#### Squad

- Anna
- Lauren

#### Scope of work

- Feature enhancements (Lauren leads, Anna support)
  - Determine priority
  - Spec'ing