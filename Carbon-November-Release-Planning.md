# Project teams

Project teams for the November Release are defined in terms to define who is Accountable, Responsible, must be Consulted with, and who should stay Informed as projects kick off and move towards completion. By defining and identifying project stakeholders, each team is able to work in a manner most efficient for their team to meet their project's outcomes.

**Accountable** - The person responsible with seeing the project through to completion. In addition to item completion with the Responsible team members, the Accountable team member:

* Coordinates / delegates item definition with the Responsible team (e.g. could be creating a project board in GH or a project issue to track efforts)
* Creates a private Slack channel for the project and invites those who are Responsible, Consulted, and Informed (unless requested otherwise)
* Schedules project meetings as necessary (user research, playbacks, etc.)
* (Optional) schedules project stand-ups (in person or virtual)

**Responsible** - Primary team members completing project items, attending project stand-ups, etc.

**Consulted** - Individuals who are not working directly on the project, but should be communicated with regarding decisions and tasks.

**Informed** - Individuals who should be updated on project status and decisions made throughout the project.

# Projects

## Design system support (including component enhancements), Website support

* Accountable: @aagonzales 
* Responsible: @jnm2377, @asudoh 
* Consulted: @alisonjoseph, @jeanservaas, @mattrosno, @shinytoyrobots (for support definition)
* Informed: 

<details>
<summary>Outcomes</summary>

* Continuous improvement (process, tooling) to best engage inbound community input
* Not let valuable feedback slip through the cracks  
</details>

<details>
<summary>Scope</summary>

* Bug fixes in the codebase
* Issue triage and backlog grooming three-in-a-box (design, dev, OM)
* Self-serve documentation and FAQ (support audit findings)
* Component enhancement backlog - define scope

*Ready for dev:*

- Low contrast notifications: (https://github.com/carbon-design-system/carbon/issues/4282)
- File uploader bugs (https://github.com/carbon-design-system/carbon/issues/3587)
- 40px search field (https://github.com/carbon-design-system/carbon/issues/3457)
- Tooltip bugs: (https://github.com/carbon-design-system/carbon/issues/3208)
- Copy button bugs (https://github.com/carbon-design-system/carbon/issues/3208)
- Data table skeleton state (https://github.com/carbon-design-system/carbon/issues/3032)
- Inline loading style updates (https://github.com/carbon-design-system/carbon/issues/3040)
- New tab variation (https://github.com/carbon-design-system/carbon/issues/1329)
- React Pagination nav (https://github.com/carbon-design-system/carbon/issues/2634)

*Needs design work first:*

- Modal (https://github.com/carbon-design-system/carbon/issues/2922)
- Search functions: (https://github.com/carbon-design-system/carbon/issues/3513, https://github.com/carbon-design-system/carbon/issues/3489)
- Progress bar (https://github.com/carbon-design-system/carbon/issues/3025)
- Reusable floating menu (https://github.com/carbon-design-system/carbon/issues/1903)
- Phone number field (https://github.com/carbon-design-system/carbon/issues/3948)
- Data table style bugs (https://github.com/carbon-design-system/carbon/issues/3210)
</details>

## Theming (type tokens and size-related constraints) (cont.)

* Accountable: @joshblack 
* Responsible: @laurenmrice, @emyarod  
* Consulted: Jeff Chew, James Dow, Olivia Flory
* Informed: @jeanservaas, @mattrosno 

<details>
<summary>Outcomes</summary>

* Enable expressive typography theming for all Carbon components in a future friendly way to assist Digital Design's use of Carbon
</details>

<details>
<summary>Scope</summary>

* Add support for all tokens in our themes (focus on type tokens, others like spacing could get deferred)
* Add constraints, or update styles, such that updating size-related tokens doesn’t break a component
</details>

## Accessibility (cont.)

* Accountable: @dakahn 
* Responsible: @aledavila, @abbeyhrt 
* Consulted: @aagonzales, Sharon Snider
* Informed: Marc Johlic, Erick Renteria

<details>
<summary>Outcomes</summary>

* 100% component WCAG compliance (if not, documented deviations) to prevent adoption pushback and set adopters up for success
* Document a11y efforts, audits, justifications to demonstrate the large body of work that supports our components and build trust with IBM development teams
* Short term: currently at 32% component coverage towards WCAG compliance, get to 54%
</details>

<details>
<summary>Scope</summary>

* Tackle 12 components and bring them to WCAG compliance
  * Breadcrumb
  * Dropdown
  * Timepicker
  * FormItem
  * Loading
  * TextInput
  * TextArea
  * Tag
  * Slider
  * Select
  * OverflowMenu
  * Notifications
</details>

## Patterns (cont.)

* Accountable: @designertyler 
* Responsible: @janchild, @connor-leech 
* Consulted: @chrisconnors-ibm, @joshblack, @dakahn 
* Informed: Craig Moser, @mattrosno 

<details>
<summary>Outcomes</summary>

* Facilitate alignment around and publish the priority patterns as production-quality design guidance.
</details>

<details>
<summary>Scope</summary>

* Patterns lifecycle and governance
* Production and anatomy guidelines https://github.com/carbon-design-system/carbon-website/issues/488
* Priority patterns consolidation work, based initially on Craig's list:
  * Navigation https://github.com/carbon-design-system/carbon-website/issues/328
  * Forms https://github.com/carbon-design-system/carbon-website/issues/329
  * Notifications https://github.com/carbon-design-system/carbon-website/issues/332
  * Guide [needs issue]
* Audit of existing *main branch* patterns against checklist (Markdown template) to determine work required for completion

Stretch goals:
* Audit of existing *experimental* patterns against checklist (Markdown template) to determine work required for completion
* Audit pattern and create a spreadsheet that tracks the components used in each pattern
</details>

## Component documentation (cont.)

* Accountable: @jeanservaas 
* Responsible: @jillianhowarth, @vpicone, @alisonjoseph (implement template for component page accessibility tab)
* Consulted: @dakahn (accessibility content), @aagonzales (demo component)
* Informed: Sharon Snider, Marc Johlic, Erick Renteria (all accessibility content)

<details>
<summary>Outcomes</summary>

* Provide relevant developer documentation for our canonical implementation (React) so it's easy/simple to build high-quality web apps with Carbon
* Simplify the experience for designers to fully understand our components (what to use, when to use, how to use) via improved usage guidelines and examples
</details>

<details>
<summary>Scope</summary>

* Provide new accessibility tab on component pages, template for IBMa to populate, facilitate contribution
* Remove vanilla JS component documentation from website
  * Find new home for vanilla JS docs and provide way to find those docs when looking
* Implement demo component
  * Render React components
  * Interactive React source that can be copied/pasted
  * Variant/modifier consolidation
  * Theme switcher
* As a prototype deliverable, improve component page information architecture with supporting designs (e.g. floating anchor links)
* Identify gaps in design guidance
</details>

## Icons (cont.)

* Accountable: @joshblack 
* Responsible: @laurenmrice 
* Consulted: @vpicone 
* Informed: 

**Note:** blocked by the completion of the theming project above.

<details>
<summary>Outcomes</summary>

* Process and workflow to maintain assets (icons, pictograms) isn't manual effort to reduce maintenance overhead of the team going forward
</details>

<details>
<summary>Scope</summary>

* Figure out what is left with pictograms and finish
* General polish/refactoring for internal tooling we rely on that would make it easy to build with icons on the site
* Investigate size issue for projects using TypeScript, could mean multiple entrypoints or figuring out ways to reduce generated icon build
* Define deprecation lifecycle
* Fix bundle and import file size issues (not being able to code split)
</details>

## Theming (colors) (cont.)

* Accountable: @joshblack 
* Responsible: @laurenmrice , @tw15egan 
* Consulted: @aagonzales , @jeanservaas 
* Informed: @mattrosno 

**Note:** blocked by the completion of the icons project above.

<details>
<summary>Outcomes</summary>

* 100% of components theme-able (UI shell) so color token usage is done done
* Form a (documented) opinion on how to apply color to the page (zones? light variants?)
</details>

<details>
<summary>Scope</summary>

* Update components like UI shell to use theming tokens (or not)
* Figure out on design and dev side how we introduce zone concepts (or not)
</details>