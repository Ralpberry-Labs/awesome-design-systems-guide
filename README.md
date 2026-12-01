# Awesome Design Systems: Best Public Examples and How to Build One (2027 Guide)

**A curated guide to the best public design systems worth studying — Material, Carbon, Primer, GOV.UK, Atlassian, Fluent, Spectrum and more — plus a practical, step-by-step playbook for building your own design system with design tokens, Figma libraries, components, documentation and governance.**

If you're researching design system examples, starting a component library, or trying to convince your team to invest in one, this guide shows what the best teams publish, what to copy from each, and how to build a design system that people actually adopt.

> Last reviewed: December 2026

---

## Table of contents

- [What a design system is (and isn't)](#what-a-design-system-is-and-isnt)
- [Public design systems worth studying](#public-design-systems-worth-studying)
- [What to steal from each](#what-to-steal-from-each)
- [Open-source component libraries and headless primitives](#open-source-component-libraries-and-headless-primitives)
- [How to build a design system: the playbook](#how-to-build-a-design-system-the-playbook)
- [Design tokens in depth](#design-tokens-in-depth)
- [Components: API design checklist](#components-api-design-checklist)
- [Documentation that people read](#documentation-that-people-read)
- [Testing and quality](#testing-and-quality)
- [Governance, versioning and adoption](#governance-versioning-and-adoption)
- [Tooling](#tooling)
- [Maturity model](#maturity-model)
- [Books, articles and talks](#books-articles-and-talks)
- [Galleries, directories and communities](#galleries-directories-and-communities)
- [Exercises](#exercises)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## What a design system is (and isn't)

A **design system** is the shared set of decisions, assets and code a product organization uses to build consistent interfaces: principles, **design tokens** (color, type, spacing, motion as named values), **components** in design tools and in code, **patterns** (how components combine to solve recurring problems), **content guidelines**, **documentation**, and the **process** for evolving all of it.

| Term | What it is | Example |
|---|---|---|
| Style guide | visual rules (brand colors, logo, type) | a brand PDF |
| Pattern library / UI kit | reusable UI pieces, often only in a design tool | a Figma library |
| Component library | reusable coded components | a React or web components package |
| Design system | all of the above + tokens, docs, principles, governance | Carbon, Primer, GOV.UK |

A design system is **a product with internal customers**, not a one-off project. Systems fail when nobody owns them after launch.

Good introductions: NN/g's [Design Systems 101](https://www.nngroup.com/articles/design-systems-101/) and Figma's [Design systems 101](https://www.figma.com/blog/design-systems-101-what-is-a-design-system/).

## Public design systems worth studying

| System | Owner | Strengths | Code | Links |
|---|---|---|---|---|
| Material Design 3 | Google | tokens, dynamic color, motion, Android + web + Flutter | Jetpack Compose, Flutter, web | [m3.material.io](https://m3.material.io/) |
| Carbon | IBM | enterprise data-heavy UI, superb docs, accessibility | React, web components | [site](https://carbondesignsystem.com/), [GitHub](https://github.com/carbon-design-system/carbon) |
| Primer | GitHub | developer tools UI, tokens as code, accessibility | React, ViewComponents (Rails) | [site](https://primer.style/), [primitives (tokens)](https://github.com/primer/primitives) |
| GOV.UK Design System | UK Government Digital Service | research-backed patterns, forms, accessibility | Nunjucks/HTML/Sass | [site](https://design-system.service.gov.uk/), [govuk-frontend](https://github.com/alphagov/govuk-frontend) |
| U.S. Web Design System (USWDS) | U.S. GSA | public-service UX, maturity model | HTML/CSS/JS | [site](https://designsystem.digital.gov/), [GitHub](https://github.com/uswds/uswds) |
| NHS Digital service manual | NHS England | health service patterns, content guidance | HTML/Nunjucks | [site](https://service-manual.nhs.uk/design-system) |
| Atlassian Design System | Atlassian | tokens, product-suite consistency | React | [atlassian.design](https://atlassian.design/) |
| Fluent 2 | Microsoft | cross-platform (web, Windows, iOS, Android) | React, web components | [site](https://fluent2.microsoft.design/), [GitHub](https://github.com/microsoft/fluentui) |
| Spectrum | Adobe | creative tools, internationalization, accessibility via React Aria | React Spectrum, web components | [site](https://spectrum.adobe.com/), [React Spectrum](https://react-spectrum.adobe.com/), [GitHub](https://github.com/adobe/react-spectrum) |
| Polaris | Shopify | merchant admin UX, content guidelines; now delivered as web components (the React library was archived) | web components | [docs](https://shopify.dev/docs/api/polaris), [archived React repo](https://github.com/Shopify/polaris) |
| Lightning Design System | Salesforce | enterprise CRM patterns, one of the earliest public systems | CSS framework + LWC | [site](https://www.lightningdesignsystem.com/), [GitHub](https://github.com/salesforce-ux/design-system) |
| Gestalt | Pinterest | consumer product UI, accessibility | React | [site](https://gestalt.pinterest.systems/), [GitHub](https://github.com/pinterest/gestalt) |
| Base | Uber | brand + product foundations | React (Base Web) | [base.uber.com](https://base.uber.com/), [Base Web](https://baseweb.design/) |
| Ant Design | Ant Group | huge enterprise component set | React | [site](https://ant.design/), [GitHub](https://github.com/ant-design/ant-design) |
| PatternFly | Red Hat | open-source enterprise UI | React, HTML/CSS | [site](https://www.patternfly.org/), [GitHub](https://github.com/patternfly/patternfly) |
| Elastic UI (EUI) | Elastic | data visualization-heavy apps | React | [site](https://eui.elastic.co/), [GitHub](https://github.com/elastic/eui) |
| Pajamas | GitLab | open process, contribution in public | Vue | [design.gitlab.com](https://design.gitlab.com/) |
| Garden | Zendesk | support tooling UI | React | [site](https://garden.zendesk.com/), [GitHub](https://github.com/zendeskgarden/react-components) |
| Paste | Twilio | accessible React components, token tooling | React | [GitHub](https://github.com/twilio-labs/paste) |
| Wise Design | Wise | brand + product, fintech clarity | — | [wise.design](https://wise.design/) |
| Fiori | SAP | enterprise application guidelines | UI5, web components | [site](https://www.sap.com/design-system/fiori-design-web) |
| Workday Canvas | Workday | HR/finance enterprise UI | React | [site](https://design.workday.com/) |
| Seeds | Sprout Social | content and voice guidance alongside components | React | [seeds.sproutsocial.com](https://seeds.sproutsocial.com/) |
| Geist | Vercel | developer-product aesthetic, typography | — | [site](https://vercel.com/geist/introduction) |
| Mailchimp Content Style Guide | Intuit Mailchimp | best-in-class voice & tone docs | — | [styleguide.mailchimp.com](https://styleguide.mailchimp.com/) |

**Best picks to study first:** **GOV.UK** (how to justify every pattern with research), **Carbon** (complete, well-structured docs), **Primer** (tokens and accessibility in a developer product), **Material 3** (token architecture and theming).

## What to steal from each

- **GOV.UK:** every component page has "When to use", "When not to use", "How it works" and links to research. Copy this page template.
- **Carbon:** clear separation of *guidelines*, *usage*, *style*, *code* and *accessibility* tabs per component.
- **Material 3:** a three-tier token model (reference → system → component) and dynamic color from a seed.
- **Primer:** tokens stored as data ([primer/primitives](https://github.com/primer/primitives)) and compiled to CSS, JS and Figma.
- **USWDS:** a published [maturity model](https://designsystem.digital.gov/maturity-model/) for teams adopting the system.
- **Spectrum / React Aria:** accessibility and internationalization logic separated from styling in [React Aria](https://react-aria.adobe.com/).
- **Mailchimp:** content design as a first-class part of the system — voice, tone, grammar, inclusive language.
- **Atlassian:** design tokens rolled out across a large product suite, with migration guidance.
- **GitLab Pajamas:** decisions and contributions happen in public issues — a model for transparent governance.
- **Polaris:** a reminder that systems evolve: Shopify moved from a React library to web components; plan for change in your architecture.

## Open-source component libraries and headless primitives

You don't have to build every component from scratch. Choose a base according to how much visual control you need:

| Library | Type | Stack | Best for |
|---|---|---|---|
| [Radix Primitives](https://www.radix-ui.com/) | headless, accessible | React | custom-styled systems ([GitHub](https://github.com/radix-ui/primitives)) |
| [React Aria](https://react-aria.adobe.com/) | headless hooks/components | React | maximum accessibility + i18n |
| [Base UI](https://base-ui.com/) | headless | React | unstyled accessible components |
| [Ark UI](https://ark-ui.com/) | headless | React, Vue, Solid, Svelte | multi-framework systems |
| [Headless UI](https://headlessui.com/) | headless | React, Vue | Tailwind projects |
| [shadcn/ui](https://ui.shadcn.com/) | copy-into-your-repo components | React + Tailwind + Radix/Base UI | owning your component code from day one ([GitHub](https://github.com/shadcn-ui/ui)) |
| [Radix Themes](https://www.radix-ui.com/themes/docs/overview/getting-started) | styled | React | quick start with good defaults |
| [MUI](https://mui.com/) | styled (Material) | React | full-featured apps |
| [Chakra UI](https://www.chakra-ui.com/) | styled, themeable | React | rapid product UI |
| [Mantine](https://mantine.dev/) | styled, themeable | React | large component + hooks set |
| [Bootstrap](https://getbootstrap.com/) | CSS framework | HTML/CSS/JS | simple sites, legacy |
| [Lit](https://lit.dev/) / [Stencil](https://stenciljs.com/) | web component tooling | framework-agnostic | systems that must serve multiple frameworks |

**Best pick:** for a new React design system, **headless primitives (Radix, React Aria or Base UI) + your own tokens and styling**. You get accessibility for free and full control over the look. If several frameworks must consume your system, build with **web components** (Lit).

## How to build a design system: the playbook

### Phase 1 — Make the case (1–2 weeks)

1. **Interface inventory:** screenshot every button, input, modal, color and font size in your product. Put them on one board. The duplication (e.g., "we have 14 button styles and 37 grays") is your business case.
2. Estimate the cost: time spent rebuilding the same components, inconsistency bugs, accessibility issues.
3. Define the **scope and customers**: which products, which platforms, which teams.
4. Get a sponsor and at least part-time owners from both design and engineering.

### Phase 2 — Foundations (2–6 weeks)

1. **Principles:** 3–5 opinionated statements that help resolve disagreements ("Clarity over density").
2. **Design tokens:** color (primitive scale + semantic roles), typography scale, spacing scale (e.g., 4px base), radius, elevation/shadow, motion durations and easing, breakpoints. See [Design tokens in depth](#design-tokens-in-depth).
3. **Theming:** light and dark from day one if you'll ever need it — retrofitting is painful.
4. **Accessibility baseline:** WCAG 2.2 AA contrast, focus styles, target sizes.
5. **Iconography and illustration** rules.

### Phase 3 — Core components (6–12 weeks)

Start with what appears most often in the inventory. A typical first set:

| Priority | Components |
|---|---|
| 1 | Button, Link, Icon, Text/Heading, Stack/Layout primitives |
| 2 | Input, Textarea, Select, Checkbox, Radio, Switch, Form field (label, hint, error) |
| 3 | Card, Modal/Dialog, Tooltip, Popover, Menu, Tabs |
| 4 | Toast/Notification, Alert/Banner, Badge, Avatar, Spinner/Skeleton |
| 5 | Table/Data grid, Pagination, Date picker, Combobox |

Build each component **in design and code together**, with the same names, the same variants and the same props/properties. Use [Figma Code Connect](https://github.com/figma/code-connect) to show real code snippets in Figma Dev Mode.

### Phase 4 — Documentation and launch (2–4 weeks)

- A docs site with getting started, foundations, component pages, and contribution guide.
- Migration guides for one pilot product team. Pair with them; ship one real feature using the system.

### Phase 5 — Operate (forever)

- Versioning, changelog, deprecation policy.
- A contribution model, office hours, a request backlog.
- Adoption metrics: % of UI built from system components, number of detached Figma instances, overrides in code.

## Design tokens in depth

Design tokens are named, platform-agnostic design decisions stored as data and transformed into code for each platform (CSS variables, Swift, Kotlin, JS, Figma variables).

**Standard:** the W3C Design Tokens Community Group published the [first stable version (2025.10) of the Design Tokens specification](https://www.w3.org/community/design-tokens/2025/10/28/design-tokens-specification-reaches-first-stable-version/) in October 2025 ([spec and reports](https://www.designtokens.org/technical-reports/), [designtokens.org](https://www.designtokens.org/)). Aim to store tokens in this format so tools interoperate.

**A three-tier token architecture** (used in some form by Material 3, Atlassian and many others):

| Tier | Purpose | Example name | Example value |
|---|---|---|---|
| Primitive / reference | the raw palette | `color.blue.600` | `#2563eb` |
| Semantic / system | meaning and role | `color.action.primary.background` | `{color.blue.600}` |
| Component | component-specific overrides | `button.primary.background` | `{color.action.primary.background}` |

Theming (dark mode, brands, high contrast) swaps the semantic → primitive mapping; component code never changes.

Example token file (DTCG format):

```json
{
  "color": {
    "blue": {
      "600": { "$type": "color", "$value": "#2563eb" }
    },
    "action": {
      "primary": {
        "background": { "$type": "color", "$value": "{color.blue.600}" }
      }
    }
  },
  "space": {
    "200": { "$type": "dimension", "$value": { "value": 8, "unit": "px" } }
  }
}
```

**Tools:**

- [Style Dictionary](https://styledictionary.com/) — the most widely used open-source token build tool ([GitHub](https://github.com/style-dictionary/style-dictionary)).
- [Tokens Studio](https://tokens.studio/) — manage tokens in Figma and sync with Git (freemium).
- [Figma variables](https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma) — native token-like variables with modes (light/dark, brands).

Naming tips: name by **role**, not by value (`text.subtle`, not `gray.500`); keep a consistent order (category → property → variant → state); document every semantic token with an example.

## Components: API design checklist

For every component, before calling it done:

- [ ] Name matches in Figma and code.
- [ ] Variants and props are the same in both (`variant="primary" | "secondary"`, `size="sm" | "md"`).
- [ ] All states designed and built: default, hover, focus-visible, active, disabled, loading, error, empty.
- [ ] Keyboard support and ARIA roles follow the [ARIA Authoring Practices patterns](https://www.w3.org/WAI/ARIA/apg/patterns/).
- [ ] Works with long text, translation (30–40% longer strings), right-to-left layouts.
- [ ] Uses only tokens — no hard-coded colors or spacing.
- [ ] Composition over configuration: prefer slots/children to dozens of boolean props.
- [ ] Controlled and uncontrolled usage where relevant.
- [ ] Documented with do/don't examples and "when not to use".
- [ ] Tested: unit, visual regression, accessibility.

Look at how dozens of systems implement the same component in [The Component Gallery](https://component.gallery/), and follow community standards work at [Open UI](https://open-ui.org/).

## Documentation that people read

A good component page (modelled on GOV.UK and Carbon):

1. One-sentence description + live example.
2. **When to use / when not to use** (with the alternative component).
3. Anatomy diagram.
4. Variants and states.
5. Content guidelines (labels, microcopy).
6. Accessibility notes (keyboard, screen readers).
7. Code: props table, examples, copy-paste snippets.
8. Related components and research links.
9. Changelog / status (alpha, beta, stable, deprecated).

Doc platforms: [Storybook](https://storybook.js.org/) (component workshop and docs; [docs](https://storybook.js.org/docs)), [zeroheight](https://zeroheight.com/) (paid), [Supernova](https://www.supernova.io/) (paid), [Knapsack](https://www.knapsack.cloud/) (paid), or a custom site (Docusaurus, Astro, Next.js). See [componentdriven.org](https://www.componentdriven.org/) for the component-driven development approach.

## Testing and quality

| Test | Tool examples | Catches |
|---|---|---|
| Unit / interaction | Testing Library, Storybook interaction tests | broken behavior |
| Visual regression | [Chromatic](https://www.chromatic.com/) (freemium, by the Storybook team), [Playwright screenshots](https://playwright.dev/docs/test-snapshots) | unintended visual changes |
| Accessibility | [axe-core](https://github.com/dequelabs/axe-core) ([Deque axe](https://www.deque.com/axe/)), manual screen reader testing | contrast, roles, labels |
| Token linting | build checks in Style Dictionary, custom scripts | hard-coded values, missing tokens |
| Figma hygiene | library analytics, detached-instance counts | drift between design and code |

Automated accessibility tools catch only part of the issues; always do manual keyboard and screen-reader checks.

## Governance, versioning and adoption

**Team models:**

| Model | How it works | Risk |
|---|---|---|
| Centralized | a dedicated team builds everything | becomes a bottleneck, disconnected from products |
| Federated | product teams contribute, a small core team curates | needs strong review process |
| Hybrid | core team owns foundations and core components; teams contribute patterns | most common in practice |

**Practices that work:**

- Semantic versioning; changelogs written for consumers; codemods for breaking changes.
- A clear **deprecation policy** (e.g., deprecated for one major version before removal).
- **Contribution process:** proposal → design review → build → docs → release. Publish it.
- Office hours and a public roadmap.
- **Measure adoption:** component coverage in code (static analysis of imports), Figma library analytics, satisfaction surveys of designers and developers.
- Celebrate teams that adopt; make the system the easiest path, not a mandate.

Brad Frost's article on [the design system ecosystem](https://bradfrost.com/blog/post/the-design-system-ecosystem/) explains how core systems, product-specific layers and recipes fit together.

## Tooling

| Need | Tools |
|---|---|
| Design | [Figma](https://www.figma.com/) libraries, variables, [Dev Mode](https://www.figma.com/dev-mode/), [Code Connect](https://github.com/figma/code-connect); [Penpot](https://penpot.app/) (open source) |
| Tokens | [Style Dictionary](https://styledictionary.com/), [Tokens Studio](https://tokens.studio/) |
| Components | React/Vue/Svelte, [Lit](https://lit.dev/) for web components, [Tailwind CSS](https://tailwindcss.com/) with [theme variables](https://tailwindcss.com/docs/theme) |
| Workshop/docs | [Storybook](https://storybook.js.org/) |
| Visual tests | [Chromatic](https://www.chromatic.com/), Playwright |
| Accessibility | [axe-core](https://github.com/dequelabs/axe-core) |
| Figma automation | [Figma REST API](https://developers.figma.com/docs/rest-api/) |
| Layout/type helpers | [Every Layout](https://every-layout.dev/) (layout primitives; paid book, free articles), [Utopia](https://utopia.fyi/) (fluid type and space scales) |

## Maturity model

A simple way to assess where you are:

| Level | Description |
|---|---|
| 0 — None | every team builds its own UI |
| 1 — Style guide | shared colors and fonts, maybe a Figma file |
| 2 — Library | shared components in design *or* code |
| 3 — System | tokens + components in design *and* code, documented, versioned |
| 4 — Product | dedicated owners, roadmap, contribution model, adoption metrics |
| 5 — Platform | multi-brand/multi-platform theming, automation, measured business impact |

USWDS publishes a more detailed [maturity model](https://designsystem.digital.gov/maturity-model/) for teams adopting it.

## Books, articles and talks

| Resource | Cost | Why |
|---|---|---|
| [*Atomic Design*](https://atomicdesign.bradfrost.com/) (Brad Frost) | free online | the classic mental model: atoms → molecules → organisms → templates → pages; also [the original post](https://bradfrost.com/blog/post/atomic-web-design/) |
| [*Design Systems*](https://www.smashingmagazine.com/printed-books/design-systems/) (Alla Kholmatova, Smashing) | paid | functional vs perceptual patterns, team culture |
| *Design That Scales* (Dan Mall, Rosenfeld Media) | paid | practical playbook for launching a system |
| [Brad Frost's blog](https://bradfrost.com/blog/) | free | ongoing design system writing |
| [EightShapes on Medium](https://medium.com/eightshapes-llc) (Nathan Curtis) | free | deep articles on tokens, documentation, governance |
| [NN/g Design Systems 101](https://www.nngroup.com/articles/design-systems-101/) | free | concise intro |
| [Figma best practices](https://www.figma.com/best-practices/) | free | building libraries and components in Figma |
| [UXPin design systems guides](https://www.uxpin.com/design-systems) | free | articles and checklists |
| [Into Design Systems](https://www.intodesignsystems.com/) | free + paid | conference talks and courses |
| [Clarity conference](https://www.clarityconf.com/) | paid event | design-systems-focused conference |

## Galleries, directories and communities

- [The Component Gallery](https://component.gallery/) — the same component compared across many public design systems.
- [Design Systems Repo](https://designsystemsrepo.com/) — directory of public systems and articles.
- [Adele by UXPin](https://adele.uxpin.com/) — comparison table of public design systems.
- [Design Systems Surf](https://designsystems.surf/) — searchable collection of systems.
- [designsystems.com](https://www.designsystems.com/) — articles by Figma.
- [alexpate/awesome-design-systems](https://github.com/alexpate/awesome-design-systems) and [klaufel/awesome-design-systems](https://github.com/klaufel/awesome-design-systems) — community lists on GitHub.
- [Sparkbox Design Systems Survey](https://sparkbox.com/foundry/design_system_survey) — industry survey data on how teams run systems.

## Exercises

1. **Interface inventory:** catalog every button and color in an app you use; count duplicates.
2. **Token refactor:** take a small site, replace every hard-coded color/spacing with semantic tokens, and add dark mode by swapping only the semantic layer.
3. **Style Dictionary pipeline:** write tokens in DTCG JSON; output CSS variables and a JS module.
4. **Build three components** (Button, TextField, Dialog) on Radix or React Aria with your tokens; document them in Storybook with all states.
5. **Write a GOV.UK-style component page** for your Dialog including "when not to use".
6. **Accessibility audit:** run axe on your Storybook, then test each component with only a keyboard and a screen reader.
7. **Compare systems:** pick one component (e.g., Tabs) and compare its docs across Carbon, Material, GOV.UK and Primer; write down what you'd copy.
8. **Governance doc:** write a one-page contribution and deprecation policy for your system.

## FAQ

**What is the best design system to learn from?**
GOV.UK for research-backed patterns, Carbon for complete documentation, Material 3 for tokens and theming, and Primer for a developer-focused product.

**Do small teams need a design system?**
Not a big one. Start with tokens and 5–10 core components in a shared library; grow it as duplication appears.

**Should we build our own or use an existing one like Material or MUI?**
Use an existing system when speed matters more than brand differentiation. Build your own (on headless primitives) when you need a distinct brand or serve multiple products long term.

**What are design tokens?**
Named design decisions (colors, spacing, type, motion) stored as data and compiled to every platform, so one change updates design tools and code consistently.

**How long does it take to build a design system?**
A useful first version (foundations + ~15 core components + docs) typically takes a small team a few months. Maintaining it is ongoing work.

**Figma components or code components first?**
Both together. A system that exists only in Figma drifts away from what ships; one that exists only in code leaves designers guessing.

**How do we get teams to adopt it?**
Make it the easiest path: great docs, fast support, pairing with pilot teams, and fixing their requests quickly. Mandates without support breed workarounds.

**Atomic design or something else?**
Atomic design is a helpful mental model, not a folder structure you must follow. Many teams use simpler tiers: foundations → components → patterns.

## Where to go next

- **Multi-brand theming** with token modes.
- **Cross-platform systems** — tokens compiled for iOS, Android, Flutter and web.
- **Content design systems** — voice, tone and terminology at scale.
- **Design system ops** — automation, release tooling, adoption analytics.

## Contributing

Know a public design system with great docs that's missing, or found a link that moved? Open an issue or pull request with a one-line description in your own words. Only list systems with publicly accessible documentation.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
