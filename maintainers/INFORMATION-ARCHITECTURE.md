# Information architecture

This is the **single owner of the wiki's navigation taxonomy and reader-facing information architecture**. For build commands, Markdown handling and website maintenance, see [Maintaining the wiki](MAINTAINING.md); for editorial purposes and writing limits, see [Design goals](DESIGN-GOALS.md) and [the writing standard](STYLE.md).

The architecture is informed by [issue #173](https://github.com/ho-henry-senior/ai-wiki/issues/173). Guides should simplify Articles navigation without concealing content. Current implementation details and preferred future behaviour are distinguished where they differ.

## Principles

1. **A Guide simplifies navigation.** Group related pages under a meaningful entry instead of listing each chapter separately in broad Articles navigation. Do not create a Guide just to fill a category.
2. **One canonical page; multiple paths to it.** A page may be linked from Goals, a Guide, another Article, Reference, tags, featured links, search, or the sitemap. Do not copy it to make another entry.
3. **A deep link is a complete reading experience.** A reader landing directly on a chapter or Reference page must understand what it does without reading a preceding page. Give unobtrusive context and a route to the Guide.
4. **Primary navigation is not the complete inventory.** A concise Articles list must not imply that the hidden Guide chapters are unsearchable, unlinked or omitted from the sitemap.
5. **Order is meaningful, not automatic.** Ordered Guides use Previous/Next, and may use chapter numbers. Thematic Guides should offer independent, unnumbered choices.
6. **Different kinds of metadata answer different questions.** Editorial content type, intended outcome, topic tags, navigation home, and Guide membership do not stand for one another.

## Dimensions of the content model

**Primary navigation lane** (`lane`): Which top-level section and sidebar provide primary context? One lane per navigated page: `goals`, `guides`, `articles`, `case-studies`, `reference`.

**Editorial type** (`type`): What kind of page is this? `overview`, `advice`, `how-to`, `pattern`, `explanation`, `reference`, `case-study`, `exploration`; **not** a second lane.

**Outcome** (`goal`): Which of the four outcomes does this most directly support? `alignment`, `economy`, `security`, `traceability`; optional when a single primary outcome is not clear.

**Topic discovery** (`tags`): What topics does this page substantially cover? Flat, controlled vocabulary; a complementary way in, not a hierarchy.

**Curated collection** (`site/guides.mjs`): Which reading route connects this page to related material? Guides and multi-page case studies share the registry; membership does not change a page's editorial lane.

**Reading structure** (ordered/thematic reading-route definition in `site/guides.mjs`): Is there a necessary sequence? Show Previous/Next only for an ordered Guide, and number its chapters unless the sequence is a suggestion rather than steps.

**Stable identity** (published URL and source file): Where can the page always be linked? Keep one canonical published URL; section membership does not create copies.

The file's location under `content/` is an authoring arrangement, **not** a navigation taxonomy. For example, content authored under `content/reference/` can be linked from Guides without moving the source or URL.

### Page types

A page's editorial type describes **how to use the content**, not where it appears in the website:

- `overview` — entry point to an outcome or coherent group of approaches.
- `advice` — concise recommendation under a Goal, with its rationale and where to act.
- `how-to` — practical steps for a task and how to check the result.
- `pattern` — reusable practice or building block.
- `explanation` — why an idea works and how concepts relate.
- `reference` — reusable facts, instructions, examples, catalogues or checklists for lookup.
- `case-study` — an observed application, results and limitations.
- `exploration` — a provisional investigation rather than established advice or a case study.

A Guide is a collection, **not** an editorial page type. A `reference`-type page may appear in the Guides lane when it serves as the entry to a group, and a `how-to` may be a canonical Reference resource when direct lookup is its primary purpose. Review actual reader needs rather than enforcing a one-to-one type/lane mapping.

### Five lanes

- **Goals** — four desired outcomes: Alignment, Economy, Security, and Trust & Traceability. Each overview states its [core points](#core-points) and links to supporting content. A goal overview's advice is organised under that goal.
- **Guides** — coherent collections presented through one clear entry point. A Guide may be ordered, or thematic with independent resources. A Guides-lane chapter can be nested under its entry in the section navigation.
- **Articles** — independent explanations, patterns and perspectives that readers can browse without first choosing a Guide. Do not force all practical how-tos into Guides.
- **Case studies** — documented applications of agents: context, actual workflow, outcomes, evidence, limitations and transferable lessons. The landing page lists studies without inventing a hierarchy.
- **Reference** — reusable instructions, checklists, catalogues, examples, definitions and source material that readers often need directly.

Each published page has at most one primary lane; pages with no lane may remain accessible without an active primary navigation section. **Lane** affects the active top navigation item and its sidebar; **type** describes the editorial form, so a chapter can still be an `explanation`, and a file authored under `content/reference/`, such as _Install an existing skill_, can sit in the Guides lane as a Skills chapter.

### Core points

A goal has **two to five core points**: the few things a reader should take away. This is a guideline, not a quota. Fewer than two suggests it is not a collection; more than five, that it has not decided what matters most. Alignment is the current exception: it has one core point, because its whole task cycle became one Guide, _Define, steer, and verify a task_ ([#213](https://github.com/ho-henry-senior/ai-wiki/issues/213)).

Each core point has **one clear home for its substantive explanation**. The home can be any of these:

- **An existing page,** when one page already covers the point. Security's _Prompt injection_ point links straight to its page, which states the point and routes readers to the controls.
- **A routing page** (`type: advice`), when several pages each contribute part of the advice. Economy's two points work this way.
- **A section of the overview,** when nothing substantial sits behind the point. Security's _Untrusted code execution_ point works this way, since its page was folded into the overview in [PR #246](https://github.com/ho-henry-senior/ai-wiki/pull/246).

Choose the home that serves the reader; don't create a page just to fill the structure. A routing page must earn the extra click with a decision, a synthesis or a route that the overview doesn't already give. If it only repeats the overview's summary and lists links, make it a section instead.

Guides don't follow this count. A Guide is a reading route, so its length follows the reader's journey, and its chapters needn't be core points.

Trust & Traceability piloted keeping its core points as sections of the overview ([#183](https://github.com/ho-henry-senior/ai-wiki/issues/183)). The pilot ended in [#239](https://github.com/ho-henry-senior/ai-wiki/issues/239): each section had enough substance for a page, and the overview grew into a second guide. Its two points now link to advice pages: _Accountable approval_ and _A record through your delivery process_, which also covers attribution.

### Primary navigation, section listings and Guide context

These are three separate reader experiences, even if today's implementation shares underlying navigation data:

1. **Primary site navigation** offers `Goals | Guides | Articles | Case studies | Reference`.
2. **Section listings and sidebars** offer a navigable, intentionally _selective_ view. The Guides index shows Guide entries, not a duplicate list of every chapter. Articles navigation should not regain every coding-agent chapter just because that chapter is a meaningful explanation.
3. **Contextual Guide navigation** connects members of a particular collection. A deep-linked member should show a short `Part of the … guide` route near the top and suitable Guide links in context. An ordered Guide can also show Previous/Next. This context never changes the page's canonical URL or primary lane according to how the reader arrived.

The navigation tree's structure and the lane's purpose together determine broad visibility in the _current_ site; no separate navigation-visibility front-matter field is part of the agreed model.

## Guides are collections, not mandatory containers

A Guide can gather pages whose **primary purposes differ**: ordered chapters whose primary lane is Guides, and independently useful Reference resources that keep their own lane. Every current member is in the Guides lane:

- **How coding agents work** — Guides lane; ordered entry; discoverable via Guides.

- **Inside a coding agent** — Guides lane; ordered chapter; discoverable within How coding agents work.

- **What the model receives and returns** — Guides lane; ordered chapter; discoverable within How coding agents work.

- **The tool-call loop** — Guides lane; ordered chapter; discoverable within How coding agents work.

- **Session history and active context** — Guides lane; fourth ordered chapter of How coding agents work.

- **Agent roles and skills** — Guides lane; a guide group, not a Guide ([#223](https://github.com/ho-henry-senior/ai-wiki/issues/223)). A short overview explains how skills and agent roles differ and links to both Guides, which sit beneath it in the Guides listing and sidebar.

- **Skills** — Guides lane; ordered but unnumbered entry explaining what a skill is and how Copilot uses one, with the shared comparison of AGENTS.md, skills, roles and tools; discoverable via Guides.

- **Skills worth trying** — Guides lane; first Skills chapter, a short list of built-in skills and the community skills the wiki refers to; retains the canonical URL of the former _Agent skills directory_.

- **Install an existing skill** — Guides lane; second Skills chapter, on reviewing, installing and checking someone else's skill.

- **Write your own skill** — Guides lane; third Skills chapter, on placing, describing and checking a new skill; retains the canonical URL of the former _Write a SKILL.md_.

- **Test whether a skill helps** — Guides lane; fourth and final Skills chapter, on comparing a task with and without a skill.

- **Agent roles** — Guides lane; ordered entry that also explains what a role is.

- **Agile roles in agentic development** — Guides lane; first Agent roles chapter.

- **How agent roles use skills** — Guides lane; second Agent roles chapter.

- **Set up a repository for agents** — Guides lane; ordered but unnumbered entry, the repository-layout map, followed by its five resources.

- **Write repository instructions in AGENTS.md, Repository context for coding agents, Types help agents, Enable agents to run repository commands, Give agents a command interface with Just** — Guides lane; members of Set up a repository for agents, with Previous/Next but no chapter numbers.

- **Define, steer, and verify a task** — Guides lane; ordered but unnumbered entry for the task cycle that the Alignment goal explains, followed by three chapters: Agree on the problem; Turn the specification into issues; Hand off an issue and steer the implementation. The Alignment routing pages for requirements discovery and scope were folded into the first chapter ([#213](https://github.com/ho-henry-senior/ai-wiki/issues/213)).

- **Review and approve agent work** — Guides lane; developing entry for the reviewer's side of approval, alongside Trust & Traceability ([#216](https://github.com/ho-henry-senior/ai-wiki/issues/216)). Ordered but unnumbered; three chapters: Ask for small, focused changes; Identify the risks in a change; Review, decide and approve. Each leads with what is different when an agent did the work. Trust & Traceability keeps the principles and the record; _Define, steer, and verify a task_ keeps the task-level checks.

- **Choose a model and control cost** — Guides lane; ordered but unnumbered entry explaining model differences, followed by Choosing a model, Evaluating your model choice, and Understanding and controlling costs. The original article URL remains the entry point.

- **Secure a local coding agent** — Guides lane; ordered but unnumbered entry, the setup overview, followed by three chapters. The Security goal explains the risks; this Guide is the setup route.

- **Configure the sandbox and tool restrictions, Protect credentials and sensitive data, Check integrations and sandbox boundaries** — Guides lane; members of Secure a local coding agent, with Previous/Next but no chapter numbers.

The coding-agent and Agent roles chapters stay in Guides to simplify Articles navigation. The skills list moved from Reference into the Skills guide in [#208](https://github.com/ho-henry-senior/ai-wiki/issues/208): the wiki keeps a short list rather than a catalogue. A page may be linked or featured elsewhere without its active lane changing.

**Sidebar rule for the design:** the Guides sidebar should expose Guide entries, with chapter children only where they belong to the Guides navigation tree. It should not pull canonical Reference pages into the Guides sidebar. Cross-lane members instead show contextual links in the page body or Guide navigation. Avoid creating two exhaustive trees containing the same resources.

### Ordered and thematic Guides

- **Ordered:** the order is part of the Guide's instructional intent; chapter number and Previous/Next are appropriate. Each chapter must still support direct entry.
- **Ordered, unnumbered** (`numbered: false`): Previous/Next implies a sensible reading sequence, but there are no chapter numbers, because the pages are not a set of steps. Set up a repository for agents works this way.
- **Thematic:** members can be explored independently; show descriptive, unnumbered destinations rather than artificial Previous/Next. Identify the current destination accessibly.
- An ordered Guide may include a Reference page as a step in a recommended reading route without changing that page's canonical home. Reader progression does not erase independent reference use.
- Both kinds need a useful entry page and at least one additional worthwhile resource. A Guide need not have a newly written, thin introduction if an existing page already orients the reader.
- A page may conceptually relate to several Guides, but **multiple formal memberships are deferred**. Validate at most one membership until a real example justifies the UI and data model.

## Example reader journeys

**Guides → Skills → Skills worth trying → Install an existing skill → Write your own skill → Test whether a skill helps:** the reader starts with what a skill is, looks for an existing skill, installs one or writes their own, then tests it. Every chapter is a task, and each still works on direct entry from search or a link.

**Search or a link → The tool-call loop:** the page opens at its canonical URL, explains itself, indicates that it is in the ordered _How coding agents work_ Guide, and offers optional chapter navigation. No prior chapter is required to understand its basic purpose.

**Goals → practical how-to:** a Goal can link directly to a standalone Article or Reference page where that is the best action. The destination's primary navigation state is determined by its own lane, not the referring link.

**Sitemap or direct URL → any page:** the reader can reach the same canonical resource whether or not it has a separate entry in a broad Articles listing.

## Sitemap, search and canonical URL invariants

**Navigation simplification must never hide published content.**

- Every published Guide entry and member must remain reachable at its canonical URL and through ordinary internal and inbound links.
- The complete published page inventory must remain discoverable through the sitemap and search index even if a Guides-lane chapter is not listed separately under Articles.
- Prefer a **single canonical sitemap entry per published page**; a Guide can express relationships through links rather than duplicate canonical URLs.
- Do not filter a page out of the Eleventy navigation collection merely to hide it from a sidebar until the resulting sitemap behaviour has been checked.
- The GOV.UK Eleventy plugin's generated sitemap and search index have been checked against published pages with a lane: each appears exactly once in both outputs. `scripts/site-discovery.test.mjs` enforces this result on Website builds.
- The checks also ensure that Guides-lane pages do not appear in the Articles landing page or sidebar. They compare canonical URLs rather than assuming the sitemap and search index share a raw data format.
- The plugin's internal dependency on the navigation tree has **not** been established by these output tests. Do not remove a page from the navigation collection merely to hide a sidebar item without verifying the generated sitemap and search output again.

## Guide metadata and validation

**Implemented model:** `site/guides.mjs` is the single authority for Guide and multi-page case-study titles, entries, member URLs, ordered/thematic behaviour and reading order. Its `readingRoutes` registry validates membership across both types; the exported `guides` subset supplies the Guides index. Case-study entries appear only in Case studies, with their chapters nested beneath the entry in that lane. Case-study navigation uses unnumbered Previous/Next and the case-study wording, not Guide wording. Page front matter does not repeat `guide`, `guideOrder` or an entry marker. The Guides index derives entries from the registry; templates and the navigation tree look up a page's Guide through its canonical URL.

Every registry member must resolve to a published Markdown page. Validation rejects unresolved URLs, duplicate membership (including across Guides), and ordered Guides without at least two chapters. The registry's title must also match its entry page's heading, which is used as a navigation key. A thematic Guide's display order is **not** a prerequisite reading order. Independently useful Reference members retain their own lane and primary sidebar.

The Website regression checks in `scripts/site-discovery.test.mjs` verify that published navigable pages remain in the sitemap and search index, with Guides-lane pages absent from broad Articles navigation. Changes to Guide metadata and navigation must keep those tests passing. Track further implementation decisions in [#173](https://github.com/ho-henry-senior/ai-wiki/issues/173) and revisit these rules if actual reader journeys contradict them.

### Case study editorial format

Multi-page case studies may use the shared reading-route registry (`kind: "case-study"`) to give chapters a reading order and Previous/Next links. Keep `type: case-study` and `lane: case-studies` on every chapter, retain the existing entry URL, and list only the entry in the Case studies index. The Website workflow runs `scripts/case-study-series.test.mjs` after building `_site`, because it checks rendered navigation and the listing. The registry rejects duplicate memberships across Guides and case studies.

Use `type: case-study` and `lane: case-studies` for observed applications. Cover the context and objective, actual workflow, outcomes, what worked and failed, assessment against the wiki goals where relevant, evidence and limitations, and transferable lessons. These are prompts, not a mandatory set of headings. Distinguish contemporaneous evidence from participant recollections and from later changes to the implementation. Do not publish private-repository credentials, local configuration, identifying details or security-sensitive material. Keep the source page's canonical published URL when changing lanes.
