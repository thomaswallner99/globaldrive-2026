# GlobalDrive 2026/27 website: handover of the workshop demo

Status: 09.12.2026, after the website workshop (Packages A, B and C).
This package holds a **working demo** of the redesigned "Internet of Logistics" website.
It is not the published website: texts are drafts, the numbers in the interactive
elements are illustrative, and several points below still need a team decision.

## 1. What is in this package

| Path | Content |
| --- | --- |
| `HANDOVER.md` | This document |
| `index.html` | The demo website, one self-contained HTML file (CSS and JavaScript inline) |
| `assets/landing.jpg` | Full-screen landing photo (truck on a bridge) |
| `assets/partners-white.png` | Partner logos in white (TRATON Group, MAN, Scania, TUM, ITRL) |
| `slides/package_b_handover_kth.pdf` | The three handover slides Team TUM showed Team KTH in the merge |

**Run it:** open `draft/index.html` in a browser. There is no build step, no server and no
external dependency (no fonts, libraries or trackers are loaded from the internet). Any
static hosting works: GitHub Pages, GitLab Pages or a university web server.

## 2. Workshop results that are built into the demo

### Package A: content and ecosystem (Block 1)

- **Core message (headline):** "The Electric Truck is here: The Ecosystem is missing?"
- **Six layers** (names as decided in Block 1):

| Layer | Name | Guiding question on the site |
| --- | --- | --- |
| L1 | Physical Assets & Energy | What moves, carries and charges? |
| L2 | Data Acquisition & Processing | What is measured and decided on board? |
| L3 | Information Exchange | What is shared, with whom? |
| L4 | Operations & Control | What happens when, and where? |
| L5 | Business Models | Who takes part, and why? |
| L6 | Regulatory | Which rules apply everywhere? |

- **Six personas** (idea of the KTH students): Transport, OEMs, Charging & Energy,
  Data & Digital, Public sector, Society.
- **KTH roadmap idea** (core message → research gap → model → theses & learnings): not
  settled yet, see open questions.

### Package B: website structure and UX (Team TUM feedback on the first demo)

What the team said:

- **Clean, not overloaded.** A site that looks "vibe-coded" or overloaded loses credibility.
  No AI-generated filler graphics; if graphics, then high-quality ones. Not everything that
  is possible has to be done.
- **Tell a story.** A roadmap: where do I come from, where do I want to go. A different
  starting point depending on the role.
- **Choose your role** is a good entry for every stakeholder.
- **Tangible first impression.** The first screen must make the topic tangible. Everything
  must be easy to reach (two clicks is tight, but everything should be close).
- **Professional start** like the current repository site: title and personas on the left,
  partner logos on the right, preceded by a strong full-screen hook (as on last year's
  Vision 2035 site) that builds up the page while scrolling.
- **Truck as red thread:** a truck drives through the layers and gets "loaded" per layer.

Decisions of Team TUM (to be confirmed with Team KTH):

1. English only.
2. One page and one shareable link per thesis.
3. Hosting via Philipp's GitLab.
4. The main page is maintained by everyone together.
5. Each author builds and maintains their own interactive element.

Top 5 UX changes (as presented in the merge):

1. Clean hero: title, 6 personas, partner logos
2. Role selection with the research gap shown on hover
3. Truck story through the layers as red thread
4. One page and link per thesis, the real 9 topics, no placeholders
5. High-quality visuals only, nothing overloaded

### Package C: theses and their interfaces (Theresa's overview)

Taken over into the thesis pages: the main stakeholders of each thesis and its interface
("needs → delivers"), plus the observation that **no thesis focuses on regulation (L6)**,
which the site states on the L6 step. Not taken over yet: the use-case order of the theses
(Design & build → Plan & share → Operate) and the "theses on this layer" line in the depot
panel, see open questions.

## 3. Sitemap and page structure

One scroll page plus one view per thesis:

1. **Landing** (`#top`): full-screen photo with "The Internet of Logistics". On scroll it
   shrinks into the right half of the hero. This happens only once; scrolling back up
   does not replay it. Visitors who arrive with a link to a section, or who prefer
   reduced motion, skip it.
2. **Hero:** headline, one-sentence lead, the 6 personas, partner logos on the photo.
   Hovering (or focusing) a persona shows its research gap. Clicking it sets the
   perspective (shown in the header, can be cleared), highlights the relevant theses
   everywhere and scrolls to the persona's starting layer.
3. **Ecosystem** (`#journey`): "One truck, six layers". While scrolling, the truck is
   loaded with one cargo box per layer (L1 to L6). Each step: layer name, question,
   short text, theses on this layer (linked), and "Show this layer in the depot".
4. **Depot** (`#explore`): the isometric depot scene with one numbered point per thesis,
   the layer filter on the left, the info panel on the right and a "Show connections"
   toggle for the links between theses.
5. **Theses** (`#theses`): nine cards. Each opens its own view at `#thesis-1` to
   `#thesis-9` with key question, short text, stakeholders, interface, layers, place in
   the depot, connected theses, the "Try it" element and a "Copy link" button.
6. **Team & partners** (`#team`): nine students, partner logo panel.

On phones the layout stacks: photo on top, text and personas below, the truck stays
pinned at the top while the layer steps scroll underneath.

### Personas and their research gaps (draft texts, please review)

| Persona | Research gap shown on hover | Starts at |
| --- | --- | --- |
| Transport | Which truck, charging plan and shared depot give the lowest cost per tonne-kilometre once the driver is no longer the limit? | L4 |
| OEMs | Trucks are still designed around a driver and today's charging network. How the best design changes for driverless operation and shared charging is open. | L1 |
| Charging & Energy | Where, how big and for whom should charging be built when trucks charge day and night, and private depots open their chargers to others? | L1 |
| Data & Digital | The data to coordinate trucks, chargers and hubs exists, but in silos. Who shares what, where it is processed and why companies would do it is unclear. | L3 |
| Public sector | Rules for driverless, electric freight are just emerging, and none of the nine theses looks at regulation directly. Which rules unlock the system? | L6 |
| Society | How electric, automated freight changes jobs, energy use and life along the corridors is rarely looked at as one system. | L6 |

### The nine theses (working titles as of 09.12.2026)

Order alternates TUM and KTH.

| # | Author | Uni | Working title | Try it |
| --- | --- | --- | --- | --- |
| 1 | Theresa Schuller | TUM | Development of an agent-based LLM system for operational knowledge acquisition and sharing in road freight transportation | Driver note → shared knowledge |
| 2 | Alexandra Oana Panduru | KTH | Adaptive edge–cloud decision orchestration for autonomous freight systems | Placeholder with idea |
| 3 | Jonas Lippert | TUM | Influence of driverless operation on the optimal design of battery electric trucks | Scenario calculator |
| 4 | Yiqun Cui | KTH | Online charging and speed planning for an electric truck with nonlinear charging and battery degradation | Placeholder with idea |
| 5 | Luis Viertlböck | TUM | Charging infrastructure for driverless electric trucks | Charging network along a corridor |
| 6 | Maika Edberg | KTH | Learning-enabled planning for resilient electric freight corridors (**to confirm**) | Placeholder with idea |
| 7 | Damian Loh Jun Liang | TUM | Shared private charging at logistics depots: optimised depot energy management including third-party vehicles | Depot energy over 24 h |
| 8 | Hesam Ayat | KTH | Modelling the dynamics of inter-organisational data sharing in electrified road freight: a system dynamics study of drivers, barriers and policy interventions | Placeholder with idea |
| 9 | Thomas Wallner | TUM | Sharing charging infrastructure between neighbouring logistics firms: the value of information exchange in the switch to e-trucks | Shared vs. separate chargers |

All thesis texts (key question, short description, place in the scene) are drafts and must
be checked by each author. All "Try it" elements are strongly simplified and use **demo data**:
illustrative numbers for the website, not thesis results. The calculator of thesis 3 says
so directly above its inputs.

## 4. How the demo is built (for whoever edits it next)

Everything is in `draft/index.html`. The script is split into commented blocks:

| Block in the script | What to edit there |
| --- | --- |
| `LAYERS` | Layer names, questions, descriptions |
| `LAYER_GROUPS` | Which objects in the depot scene light up for which layer |
| `THESES_RAW` | One object per thesis: `who`, `uni`, `title`, `q` (key question), `about`, `stake`, `iface`, `layers`, `place`, `at` (position in the scene), `links`, `demo`, `idea`, `tbc` (to confirm) |
| `ORDER` | Display order of the theses (list of the numbers in `THESES_RAW`) |
| `LINKS_RAW` | Dashed connections between theses in the scene |
| `ROLES` | The six personas: name, who, research gap, starting layer, icon, related scene objects and theses |
| Isometric scene | The depot illustration, drawn in code as SVG (no image files) |
| Truck journey | Layer texts `JTXT`, the L6 note and the truck drawing |
| Landing | Scroll animation of the photo into the hero |
| Routing | `#thesis-n` opens a thesis as its own view |
| Demo blocks (`run…` functions) | One "Try it" element per thesis |

**Add an interactive element for a thesis:** each thesis page has an empty slot
`<div class="demo" id="demo-N">`. Write a function that fills it via
`demoFrame("<demo key>", title, bodyHtml, note)` and set the same key as `demo` in that
thesis's entry in `THESES_RAW`. The key, not the position, decides where the element
appears, so changing `ORDER` does not break it. For a separate maintenance per author,
each element could later move into its own file (e.g. `theses/<name>.js`).

**Colours:** own teal/orange palette, defined as CSS variables at the top (`--teal`,
`--accent`, `--L1` to `--L6`). The current repository site uses the TUM blues; the team has
not decided which palette to keep.

## 5. Assets and rights (please clarify before publishing)

| Asset | Source | Status |
| --- | --- | --- |
| `landing.jpg` | Supplied by Jonas on 09.12.2026 as the landing image | Usage rights to be confirmed before the site goes public |
| `partners-white.png` | Taken from the current GlobalDrive repository site | Logo use to be confirmed with the partners |
| Depot scene, truck, icons | Drawn in code for this demo | Free to use within the project |
| Team names | From the workshop | Each person's OK to publish name and photo still needed (photos not included yet) |

## 6. Open questions and next steps

1. **KTH:** confirm the decisions in section 2, especially hosting and maintenance.
2. **Roadmap vs. truck story:** does the KTH roadmap (core message → research gap → model →
   learnings) merge into the truck story, or become its own section?
3. **Thesis order:** alternating TUM/KTH (current) or Theresa's use-case order
   (Design & build → Plan & share → Operate)?
4. **Maika:** confirm topic, title and place in the depot scene.
5. **KTH theses (2, 4, 6, 8):** texts to check and interactive elements to build.
6. **All authors:** check their texts, layers, stakeholders and interface line;
   two-sentence abstract for non-experts; photo and OK to publish.
7. **Persona research gaps:** review the six draft sentences.
8. **Images:** rights for the landing photo and the logos.
9. **Palette:** keep the demo colours or return to the TUM blues of the current site.
10. **Hosting:** move the site to Philipp's GitLab once set up.

## 7. Bringing it into the existing repository

Suggested, not done yet:

This branch (`website-draft-2026-12-09`) adds the demo in the folder `draft/` and changes
no existing file, so the current site and the draft can be compared side by side
(on GitHub Pages: `/draft/`). Decide in the team which parts to take over before
anything replaces the current `index.html`.
