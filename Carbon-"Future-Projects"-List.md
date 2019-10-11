This list is in no particular order. It is a collection of future projects that we want/need to do. It can be used as a reference point for project planning, but is not necessarily a fully comprehensive list.

## Component enhancements (cont.)

<details>
<summary>Outcomes</summary>

* Push the design system forward by providing enhancements needed by the design system's customers
</details>

<details>
<summary>Scope</summary>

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

## Community components/patterns (cont.)

Defer until Carbon's mission is solidified.
* Design system or component library?
* Curated content or community-maintained content?
* Guided experiences or broad coverage?

<details>
<summary>Outcomes</summary>

* Enable community component/patterns discoverability and qualification
</details>

<details>
<summary>Scope</summary>

* To do
</details>

## Plex

Defer until globalization effort.

<details>
<summary>Outcomes</summary>

* To do
</details>

<details>
<summary>Scope</summary>

* Improve contribution documentation/guides
* Add CI, make updates/new languages easier
* Look for opportunities to refactor build pipeline with the goal of making contributions/updates easier
* Variable fonts improvementsProper sub-setting
  * Formal integration with sass styles/library
  * Documentation and guidance around usage, cost, and benefits
* Experimental CDN for design ecosystem/carbon sites hosted on IBM Cloud
</details>

- [Adoption Blockers](#adoption-blockers)
- [Carbon Website Strategy](#carbon-website-strategy)
- [Elements](#elements)
- [Charts Design Guidance](#charts-design-guidance) _(this should be done in October release)_
- [AR/VR Design Guidance](#arvr-design-guidance) _(this should be done in October release)_
- [Hacktoberfest](#hacktoberfest)
- [Components](#components)
- [Website Search](#website-search)
- [Tracking Status and Approval](#tracking-status-approval)
- [Move Carbon Website to IKS](#move-carbon-website-to-iks)


### `Adoption Blockers`
- (**need documented examples**)
- DND file uploader
- Data table sticky header

### `Carbon Website Strategy`

#### Phase 2
* Comparative analysis of other design systems. Outcome is a list of best practices as well as things to avoid.
* Create standardized content templates of content needed (topics, images) for components and patterns.
* IA further ideation and testing
* Page-level layout explorations

### `Elements`

* need more documentation on the website (need to define this)

### `Charts Design Guidance`

* Does not have to be _coded_, but should provide existing design and guidance

### `AR/VR Design Guidance`

* Does not have to be _coded_, but should provide existing design and guidance

### `Hacktoberfest` 
_deadline of 9/27_
* Identify and label issues with `Hacktoberfest` label
* Blog post/article talking about Carbon and Hacktoberfest (last years article https://medium.com/carbondesign/hacktoberfest-with-carbon-95c48943f586)

### `Components`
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

### `Website Search`
* Need to determine a Search strategy for all websites (Carbon, Design Language, Brand, Research, AI etc)
* Vince already has a working demo of a search, need to work with design for a design spec.

### `Tracking Status and Approval`
* Define our terms - for Carbon core work (to parallel tiers of community work).
* Add barriers to approval to showing things on the site, even when they're incomplete, and be clear about their use cases.
* Clearer documentation around everything.
* How to retire old work / bad work?
* Expectation setting.

### `Move Carbon Website to IKS`

Notes...

Notes from @designertyler:


## 1. `Website`
#### Squad
- @janchild (lead), @jeanservaas (lead) , @aagonzales, @connor-leech, @laurenmrice, @designertyler, @jillianhowarth, Vince?

#### Primary goals

- Component page work
-- Visual design of on-page navigation component (Jeannie)
-- Layout of component documentation in new one-page format (Jillian)
-- Testing of new component page design (Jillian & Jan)
-- Research Github issue panel inclusion on component pages (Dev)
-- Design for Github issue panel (Lauren)

- Component switcher
-- https://github.com/carbon-design-system/carbon-website/issues/357#issuecomment-538528000
-- Build out code (Vince)
-- Design iterations during build out (Anna)

- Pictograms
-- Design work to finalize (Lauren, Mike)
-- Need a dev to generate Pictograms into the Sketch Plugin so we can deliver assets in the Design Kit.

- Design kit work
-- Incorporating latest Sketch updates (Lauren, Anna) 

- Carbon Comms
-- Design work for release messaging (Jeannie)

- Content strategy and development
-- Axure tool page up on site (Connor)
-- Component template Markdown page (Connor)
-- Review of Support audit findings and plan to enhance existing guidance (Jan, Jillian)
-- Write up roles and responsibilities of the maintainer for Experimental patterns (Connor)

- Theming
-- Next steps TBD 

- Gatsby template feature enhancements
-- Vertical spacing on site to be reviewed by Design (Mike, Sadek, Jeannie, Vince)  
-- Show/hide code snippet for Gatsby template (Vince) 

- Production guidelines (Jeannie)
-- Markdown structure and syntax
-- How to make example images and spec'd images: redlines, enhancing existing guidance for margins, browser images to use, when to use large/small images, how to show details, how to show states, highlighting methods and callouts, how to display stepped content, image templates, asset files (sticker sheet).


#### Stretch goals
- [List stretch goals with links to issues]
-- Dev research approach for on-page navigation component (Alison)
-- Audit of Watson Customer Engagement content to determine what can be brought over to Carbon (JillIan/Jan)
-- Planning for Hybrid Cloud voice & tone guide content moving into Carbon (@janchild & Tom Waterton) 
-- Design systems high-level audits of content covered and content approaches cont'd (@janchild)


#### Deferred goals
- [List deferred goals with links to issues]

## 2. Patterns
#### Squad
- @mattrosno, @mjabbink, Maui, @designertyler, @connor-leech, @janchild 

#### Primary goals

- Patterns lifecycle and governance (@mjabbink, @mattrosno) 
- Priority patterns consolidation work, based initially on Craig's list (Tyler, Connor, Maui, Jan)
- Audit of existing main branch patterns against checklist (Markdown template) to determine work required for completion (Tyler)
- Audit of existing experimental patterns against checklist (Markdown template) to determine work required for completion (Tyler)
- Navigation patterns updated and assessed for production readiness (Tyler) https://github.com/carbon-design-system/carbon-website/issues/328
- Audit pattern and create a spreadsheet that tracks the components used in each pattern. (Tyler)

#### Stretch goals
- [List stretch goals with links to issues]

#### Deferred goals
- [List deferred goals with links to issues]

## 3. Plex
#### Squad
- Vince, Andrea, Abbey

#### Primary goals
- Onboard new devs to the Plex project
- Improve contribution documentation/guides
- Add CI, make updates/new languages easier
- Look for opportunities to refactor build pipeline with the goal of making contributions/updates easier

#### Stretch goals
- Variable fonts improvements
	- Proper sub-setting
	- formal integration with sass styles/library
	- Documentation and guidance around usage, cost, and benefits
- Experimental CDN for design ecosystem/carbon sites hosted on IBM cloud

#### Deferred goals
- Public CDN for Plex


## 4. Component Enhancement
#### Squad
- Anna, Lauren, Akira, Andrew

#### Primary goals
Component Enhancements:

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

#### Stretch goals
*Ready for dev:*

*Needs design work first:*
- V10 Skeleton state style (https://github.com/carbon-design-system/carbon/issues/3897)

#### Deferred goals
- [List deferred goals with links to issues]
