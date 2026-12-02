# Graph Report - CEULandingPage  (2026-12-02)

## Corpus Check
- 49 files · ~21,037 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 4, .iml 1, .ico 1)

## Summary
- 446 nodes · 721 edges · 36 communities (16 shown, 20 thin omitted)
- Extraction: 81% EXTRACTED · 18% INFERRED · 1% AMBIGUOUS · INFERRED: 132 edges (avg confidence: 0.88)
- Token cost: 512,185 input · 0 output

## Graph Freshness
- Built from commit: `455d75d6`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Root App, Sections & Shared Helpers
- Content Data & Team Rules
- npm Dependencies
- Angular Workspace & Build Config
- Deploy Workflow YAML
- Claude/Copilot Harness & Graphify
- CEU Brand & Event Media
- App Orchestration Pattern
- Header, Footer & Icons
- App Template (app.html)
- Recent Events Template
- Recent Events & Media
- Build, Node & GitHub Pages
- SEA Cup 5 Nha Trang
- Styles, Budgets & Palette
- Testing Gaps
- Stable @for Tracking
- Safe External Links
- Prettier Policy
- Schedule & Venue Links
- About Content Fields
- Brand Copy
- Focused Test Command
- No Coverage/Lint
- Standalone Components
- Module Responsibilities
- Event Media Path Debt
- Strict TypeScript
- GitHub Pages Hosting
- No Secrets Policy
- Dev Toolchain
- Node 22 Target
- Roster Editing
- Local Development

## God Nodes (most connected - your core abstractions)
1. `LocalizedTextPipe` - 30 edges
2. `Language` - 28 edges
3. `TeamDataService` - 20 edges
4. `@angular/core` - 19 edges
5. `App` - 19 edges
6. `CanTho Entixie Ultimate (CEU)` - 18 edges
7. `App Template (app.html)` - 17 edges
8. `TEAM_BRAND_ASSETS` - 16 edges
9. `RecentEventsComponent` - 14 edges
10. `TeamData` - 11 edges

## Surprising Connections (you probably didn't know these)
- `Module boundaries table` --references--> `TeamDataService`  [INFERRED]
  docs/codebase/STRUCTURE.md → src/app/services/team-data.service.ts
- `CEU Avatar Logo (Rabbit with Conical Hat)` --conceptually_related_to--> `TEAM_BRAND_ASSETS`  [INFERRED]
  public/ceu-img/avatar.png → src/app/shared/brand-assets.ts
- `CEU Wordmark Banner (Can Tho Entixie Ultimate)` --conceptually_related_to--> `TEAM_BRAND_ASSETS`  [INFERRED]
  public/ceu-img/background.png → src/app/shared/brand-assets.ts
- `Page section components list` --references--> `App`  [EXTRACTED]
  README.md → src/app/app.ts
- `Page section components list` --references--> `RecentEventsComponent`  [INFERRED]
  README.md → src/app/components/recent-events/recent-events.component.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **App data-state rendering flow (loading / error / loaded sections)** — src_app_app_app_template, src_app_app_loading_status_screen, src_app_app_error_status_screen, src_app_app_sample_notice_strip [EXTRACTED 1.00]
- **graphify graph refresh workflow (hooks, update, LLM update, force)** — claude_graphify_git_hooks, claude_graphify_update_command, claude_graphify_llm_update, claude_graphify_force_update, claude_graphify_out_generated [EXTRACTED 1.00]
- **Loi Choi Run finisher jersey photo series** — public_ceu_img_events_loi_choi_run_01_image, public_ceu_img_events_loi_choi_run_02_image, public_ceu_img_events_loi_choi_run_03_image, public_ceu_img_events_loi_choi_run_04_image, event_loi_choi_run [EXTRACTED 1.00]
- **TeamData model, validator, and spec fixture kept in sync** — src_app_models_team_data_teamdata, src_app_services_team_data_service_teamdataservice, claude_integration_test_pattern, claude_model_validator_fixture_sync_rule [EXTRACTED 1.00]
- **Southwest Hat 2024 event media** — public_ceu_img_events_southwest_hat_2024_background_image, public_ceu_img_events_southwest_hat_2024_logo_image, public_ceu_img_events_southwest_hat_2024_match_image [EXTRACTED 1.00]
- **GitHub Pages /CEULandingPage/ base path constraints** — _github_copilot_instructions_relative_data_url, _github_copilot_instructions_deploy_equivalent_build, _github_copilot_instructions_github_pages_workflow, claude_git_bash_path_conversion [INFERRED 0.85]
- **Thu Duc Ultimate x CEU match media** — public_ceu_img_events_thuduc_logo_image, public_ceu_img_events_thuduc_match_01_image, public_ceu_img_events_thuduc_match_02_image, thuduc_ultimate [INFERRED 0.85]
- **In-page anchor navigation between sections** — src_app_components_site_header_site_header_component_primary_navigation, src_app_components_site_footer_site_footer_component_site_footer_template, src_app_components_hero_hero_component_hero_template, src_app_components_about_about_component_about_template, src_app_components_recruitment_recruitment_component_recruitment_template [INFERRED 0.85]
- **SEA Cup 5 event media set** — public_ceu_img_events_seacup5_event_logo_image, public_ceu_img_events_seacup5_team_photo_01_image, public_ceu_img_events_seacup5_team_photo_02_image, event_seacup5 [INFERRED 0.85]
- **Southwest Hat 2024 sponsor group** — sponsor_fca_sports, sponsor_twenty_four_seven, sponsor_thien_phuoc, sponsor_binh_store [INFERRED 0.85]
- **Volunteer content governance docs** — docs_content_guide_content_guide, _claude_rules_content_data_content_data_rule, _github_copilot_instructions_sample_notice [INFERRED 0.85]
- **Section templates rendering {vi,en} text via localized pipe** — src_app_shared_localized_text_pipe_localizedtextpipe, src_app_components_about_about_component_about_template, src_app_components_hero_hero_component_hero_template, src_app_components_schedule_schedule_component_schedule_template, src_app_components_roster_roster_component_roster_template, src_app_components_results_results_component_results_template, src_app_components_recent_events_recent_events_component_recent_events_template, src_app_components_upcoming_event_upcoming_event_component_upcoming_event_template, src_app_components_recruitment_recruitment_component_recruitment_template [INFERRED 0.95]
- **CEU jersey colorway image set** — public_ceu_img_black_image, public_ceu_img_yellow_image, public_ceu_img_blackandyellow_image, ceu_jersey_design [INFERRED 0.95]

## Communities (36 total, 20 thin omitted)

### Community 0 - "Root App, Sections & Shared Helpers"
Cohesion: 0.07
Nodes (36): Centralized brand asset paths (public/ceu-img/, brand-assets.ts), Bilingual { vi, en } copy via LocalizedTextPipe, Reuse shared helpers (LocalizedTextPipe, content-labels, TEAM_BRAND_ASSETS, contact-icon), Naming rules (kebab-case files, PascalCase types, app- selectors), Brand assets (avatar, wordmark, jersey images), @angular/core, sampleTeamData, AboutComponent (+28 more)

### Community 1 - "Content Data & Team Rules"
Cohesion: 0.05
Nodes (42): Content data and media rule (.claude/rules), Content data conventions (stable IDs, ISO dates, enums, both vi/en), Update README / content-guide / implementation_notes on workflow changes, Root integration tests (TestBed + HttpClientTesting), TeamDataService runtime shape validation, site.sampleNotice (sample data notice), TeamData shared data contract (site, schedule, roster, results, upcomingEvent, events, recruitment, contact), public/data/team-data.json content source (+34 more)

### Community 2 - "npm Dependencies"
Cohesion: 0.06
Nodes (43): dependencies, @angular/common@^22.1.0, @angular/compiler@^22.1.0, @angular/core@^22.1.0, @angular/forms@^22.1.0, @angular/platform-browser@^22.1.0, @angular/router@^22.1.0, rxjs@~7.8.0 (+35 more)

### Community 3 - "Angular Workspace & Build Config"
Cohesion: 0.05
Nodes (38): build, serve, test, builder, configurations, defaultConfiguration, options, architect (+30 more)

### Community 4 - "Deploy Workflow YAML"
Cohesion: 0.06
Nodes (34): runs-on, steps, concurrency, cancel-in-progress, group, environment, if, needs (+26 more)

### Community 5 - "Claude/Copilot Harness & Graphify"
Cohesion: 0.08
Nodes (27): graphify skill (.claude/skills/graphify/SKILL.md), docs/codebase/ reference set (ARCHITECTURE, CONVENTIONS, CONCERNS), Copilot instructions for CanTho Entixie Ultimate, graphify-out/ generated knowledge graph (do not hand-edit), CLAUDE.md (project instructions), .claude/settings.json graphify hooks, graphify-out/GRAPH_REPORT.md, Fresh clone graphify setup (uv tool install graphifyy) (+19 more)

### Community 6 - "CEU Brand & Event Media"
Cohesion: 0.13
Nodes (32): CEU Team Jersey Design, Jersey sleeve text (likely 'We love because Jesus first loved us'), CEU Rabbit-with-Conical-Hat Logo Mark, CanTho Entixie Ultimate (CEU), Ultimate Frisbee Hat Tournament, Loi Choi Run, Southwest Hat 2024, Thu Duc Ultimate x CEU match (+24 more)

### Community 7 - "App Orchestration Pattern"
Cohesion: 0.09
Nodes (16): content-labels.ts and contact-icon component reuse, app.html section composition order, Standalone section components (src/app/components/<section-name>/), app.ts only orchestrates; sections in components/, Routing intentionally unused, Signals in App, RxJS HttpClient + map(validate), inject() DI, Error and logging conventions, Reliability and fallback behavior (+8 more)

### Community 8 - "Header, Footer & Icons"
Cohesion: 0.13
Nodes (8): Contact Icon Template (inline SVG switch), ContactIconComponent, Footer Contact Links (email + socials), Site Footer Template, Language Switcher (VI/EN, aria-pressed), Primary Navigation (anchor links), Site Header Template, SiteHeaderComponent

### Community 9 - "App Template (app.html)"
Cohesion: 0.14
Nodes (10): App Template (app.html), Error Status Screen (role alert), Loading Status Screen (aria-live polite), Main Content Landmark (#main-content), Sample Content Notice Strip (site.sampleNotice), Jersey Gallery Template, JerseyGalleryComponent, Upcoming Event Meta Description List (+2 more)

### Community 10 - "Recent Events Template"
Cohesion: 0.14
Nodes (14): About Section Template, Mission Values Grid (site.values), About Stats Grid (site.stats), Hero Section Template, Hero Ticker (Team highlights), Event Image Gallery, Event Matchup / Host Display, Recent Events Template (+6 more)

### Community 11 - "Recent Events & Media"
Cohesion: 0.15
Nodes (8): Recent event media and fields (host, hostLogo, endDate, fit contain, background), Events display order sorted by ISO date, not JSON order, Adding a recent event, Adding a result, Recent events added (Thu Duc friendly, Southwest Hat 2024, LOI CHOI RUN, SEACUP5), Page section components list, RecentEventsComponent, RecentEvent

### Community 12 - "Build, Node & GitHub Pages"
Cohesion: 0.20
Nodes (9): Deployment-equivalent build (--base-href /CEULandingPage/), GitHub Pages workflow (.github/workflows/deploy.yml), Node.js 22 and npm toolchain, Verified commands table, Git Bash base-href path conversion gotcha (MSYS_NO_PATHCONV=1), Node 22 as target runtime, Build and test commands, Deployment via GitHub Pages workflow (+1 more)

### Community 13 - "SEA Cup 5 Nha Trang"
Cohesion: 0.39
Nodes (8): SEA Cup 5 (Ultimate Frisbee, Nha Trang), Nha Trang, NTSEA, SEA Cup 5 event logo, NTSEA logo, SEA Cup 5 all-participants group photo, CEU team photo at SEA Cup 5, Ultimate Frisbee

### Community 14 - "Styles, Budgets & Palette"
Cohesion: 0.33
Nodes (4): angular.json build budgets (1 MB initial, 8 kB component style), Black/yellow/gold visual system and accessibility, Build budgets (1 MB initial, 8 kB component stylesheet), Palette and accessibility requirements

### Community 15 - "Testing Gaps"
Cohesion: 0.67
Nodes (3): No lint, coverage, E2E, security scan, Deployment does not run tests, Testing known gaps (no E2E, a11y, schema validation)

## Ambiguous Edges - Review These
- `SEA Cup 5 all-participants group photo` → `CanTho Entixie Ultimate (CEU)`  [AMBIGUOUS]
  public/ceu-img/events/seacup5-team-photo-01.png · relation: depicts
- `NTSEA` → `SEA Cup 5 (Ultimate Frisbee, Nha Trang)`  [AMBIGUOUS]
  public/ceu-img/events/seacup5-ntsea-logo.png · relation: conceptually_related_to
- `.gitattributes (graphify-out evidence)` → `Large graph.json PR diffs expected`  [AMBIGUOUS]
  docs/codebase/STRUCTURE.md · relation: conceptually_related_to
- `CEU Black Jersey Mockup (front/back)` → `Jersey sleeve text (likely 'We love because Jesus first loved us')`  [AMBIGUOUS]
  public/ceu-img/black.png · relation: depicts
- `Black circular animal-line logo` → `Southwest Hat 2024`  [AMBIGUOUS]
  public/ceu-img/events/southwest-hat-2024-background.png · relation: conceptually_related_to
- `CUTE wordmark` → `Southwest Hat 2024`  [AMBIGUOUS]
  public/ceu-img/events/southwest-hat-2024-logo.png · relation: conceptually_related_to

## Knowledge Gaps
- **74 isolated node(s):** `Error Status Screen (role alert)`, `Loading Status Screen (aria-live polite)`, `Sample Content Notice Strip (site.sampleNotice)`, `Mission Values Grid (site.values)`, `About Stats Grid (site.stats)` (+69 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 179 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **20 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `TeamDataService` connect `Content Data & Team Rules` to `Root App, Sections & Shared Helpers`, `App Orchestration Pattern`?**
  _High betweenness centrality (0.174) - this node is a cross-community bridge._
- **Are the 11 inferred relationships involving `LocalizedTextPipe` (e.g. with `About Section Template` and `Hero Section Template`) actually correct?**
  _`LocalizedTextPipe` has 11 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Error Status Screen (role alert)`, `Loading Status Screen (aria-live polite)`, `Sample Content Notice Strip (site.sampleNotice)` to the rest of the system?**
  _74 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Root App, Sections & Shared Helpers` be split into smaller, more focused modules?**
  _Cohesion score 0.07420091324200913 - nodes in this community are weakly interconnected._
- **Why does `TEAM_BRAND_ASSETS` connect `Root App, Sections & Shared Helpers` to `Content Data & Team Rules`, `CEU Brand & Event Media`?**
  _High betweenness centrality (0.136) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `SEA Cup 5 all-participants group photo` and `CanTho Entixie Ultimate (CEU)`?**
  _Edge tagged AMBIGUOUS (relation: depicts) - confidence is low._
- **What is the exact relationship between `NTSEA` and `SEA Cup 5 (Ultimate Frisbee, Nha Trang)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._