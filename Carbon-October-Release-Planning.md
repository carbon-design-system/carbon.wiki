Projects for October release **grouped by primary discipline**, ranked by importance.

`Support` is ongoing. Carbon team will staff the projects fully for their best delivery, not try to spread out all the team across all the projects!

~Strikethrough~ text is *not* in scope for the October release, but is listed as reference for longer term roadmap of these projects.

### 1. `Support`

#### Squad

* 1 Dev
* 1 Design

#### Scope of work

* Support is intended to fix things that are _broken_, i.e. bugs. This includes triage of these bugs based on their severity and importance.
* Outcome: audit of inbound questions identifying opportunities for better documentation.
* Support does not prioritize;
  - Feature requests
  - Expanded functionality or change request to existing functionality
  - "How to use" Carbon requests
* Support will provide responses to incoming requests, pull requests, and give information on where these pieces of work will fall within our release roadmap

# Development-driven projects

### 1. `Theming`

#### Squad

* TBD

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
- ~Blog about new theming capabilities~
- ~Update theme sandbox / merge theme sandbox into website~

### 2. `Accessibility`

#### Squad

* DA (lead)
* TBD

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

# Content/design-driven projects

### `Carbon website content audit and strategy, part 2`
With initial audits in hand, moving in to phase 2:
* Comparative analysis of other design systems. Outcome is a list of best practices as well as things to avoid.
* Create standardized content templates of content needed (topics, images) for components and patterns.
* IA further ideation and testing
* Page-level layout explorations

### `Elements`

* need more documentation on the website (need to define this)

### `Charts on the website`

* Does not have to be _coded_, but should provide existing design and guidance

### `AR/VR design on the website`

* Does not have to be _coded_, but should provide existing design and guidance

### `Hacktoberfest` 
_deadline of 9/27_
* Identify and label issues with `Hacktoberfest` label
* Blog post/article talking about Carbon and Hacktoberfest (last years article https://medium.com/carbondesign/hacktoberfest-with-carbon-95c48943f586)

### `Component work`
* Data table sticky header
* Refined "on focus" behavior for side nav, and fix collapse state for sub-menu
* Modals - minimum re-evaluate from design perspective
* Date picker - accessibility/feature complete - alternative to current solution
* (High contrast menus - if not captured in 10.4)
* No "general component work"
* solicit clear "we need this to ship by Think 2020" list of component requests from product teams
* React first approach - NO vanilla only work
* "Definition of done" and clearer metrics demonstrating quality/stability
* Updated component display on the website (React, not vanilla)
* "Specifying a date in some way" component - (deviate from existing Date Picker UX) Flatpickr alternative? Flatpickr risks? Web component approach? http://airbnb.io/react-dates/

### `Brand team priorities`
* We need a dev fulltime to support Brand/Mike/Russell website issues/bugs/enhancements. _Should this be part of general support project/team?_
* Need the ability to control table column width on websites
* Spacing adjustments for all websites (spacing audit continuation)
* IDL - homepage card mobile ordering

### `Video player`
* Can't use Vimeo/YouTube etc on websites, does not work in China, a11y concerns
* Need talk to Conrad about designs/technical requirements
* Where does this live, core Carbon? Digital? 

### `Website Search strategy`
* Need to determine a Search strategy for all websites (Carbon, Design Language, Brand, Research, AI etc)
* Vince already has a working demo of a search, need to work with design for a design spec.

### `Status/Approval for Prototypes/In Progress/Production-ready work`
* Define our terms - for Carbon core work (to parallel tiers of community work).
* Add barriers to approval to showing things on the site, even when they're incomplete, and be clear about their use cases.
* Clearer documentation around everything.
* How to retire old work / bad work?
* Expectation setting.

### `Theming`
* Resolve issues with supported themes
* Support Digital themes
* "v9 for v10" theme
* ~documentation for themes~
* ~polish sandbox for public use~
* ~address overuse of high-contrast moments in product UI~
* ~UI Shell theming~

### `Move Carbon Website to IKS`
