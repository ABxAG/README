# Universal README & Project Documentation Standard
## Version 3.3 · Modern · Advanced · AI-First · Reusable for Any Project

> A practical, project-independent standard for creating accurate, attractive, useful, and maintainable documentation and project deliverables.

**Applies to:** Websites, web apps, mobile apps, desktop software, APIs, libraries, SDKs, CLI tools, Telegram bots, automation, serverless systems, infrastructure, data/AI projects, games, and open-source repositories.

**Default creator credit:** **Created By : @ABsUP**

---

# 1. Mission and Core Principles

A README is the front door to a project. It should help the intended reader quickly understand what the project does, decide whether it is relevant, try or install it, use it, and find help.

Every project must follow these principles:

1. **Clarity:** Explain the project in language its intended audience understands.
2. **Accuracy:** Describe what exists today, not what is merely planned.
3. **Usability:** Give readers a clear next step.
4. **Reproducibility:** Setup and usage instructions should work as written.
5. **Discoverability:** Make demos, downloads, documentation, and support easy to find.
6. **Security:** Never expose credentials, private data, or sensitive operational details.
7. **Accessibility:** Keep content understandable without relying only on colour or images.
8. **Maintainability:** Update documentation when the project changes.
9. **Proportionality:** Match documentation depth to the project's complexity.
10. **AI-first production:** When an asset or component needs to be created, use suitable AI tools to produce the actual deliverable whenever possible.
11. **Attribution:** Include clear and consistent credit to **@ABsUP**, while preserving other required credits and licenses.

**Accuracy is more important than decoration.** Never invent features, metrics, compatibility, performance, uptime, security guarantees, user counts, test results, or release information.

---

# 2. Identify the Project Type

Choose the primary project type and intended audience before writing. A project may fit more than one category.

| Project type | Primary audience | Important documentation |
|---|---|---|
| Website / Web app | Visitors and developers | Live demo, screenshots, features, setup |
| Mobile app | Users and developers | Platform support, screenshots, installation, permissions |
| Desktop software | Users and developers | Downloads, OS support, installation, usage |
| API / Backend | Integrators and developers | Authentication, endpoints, schemas, examples |
| Library / SDK | Developers | Installation, compatibility, API examples, versioning |
| CLI tool | Terminal users | Installation, commands, options, examples |
| Bot / Automation | Operators and users | Capabilities, commands, setup, permissions, hosting |
| Serverless / Infrastructure | Operators and developers | Architecture, deployment, configuration, security |
| Data / AI project | Analysts and researchers | Dataset provenance, methodology, environment, reproducibility |
| Game / Interactive project | Players and developers | Demo, controls, requirements, builds |
| Documentation / Content | Readers and contributors | Scope, navigation, contribution, license |

If there are multiple audiences, put the most common user journey first and link to deeper role-specific documentation.

---

# 3. Universal README Structure

This is a reusable section library, not a requirement to include every heading in every project. Include relevant sections; omit those that do not apply. Never create empty or filler sections.

## A. First impression

| # | Section | Priority |
|---:|---|---|
| 01 | Project Identity | Required |
| 02 | One-line Summary | Required |
| 03 | Status / Badges | Optional |
| 04 | Demo / Preview | Recommended when available |
| 05 | Live Link / Download | Conditional |
| 06 | Quick Navigation | Optional |

## B. Understanding the project

| # | Section | Priority |
|---:|---|---|
| 07 | About | Recommended |
| 08 | Problem & Solution | Recommended |
| 09 | Features | Required |
| 10 | Platform / Compatibility | Conditional |
| 11 | Use Cases | Optional |

## C. Technical information

| # | Section | Priority |
|---:|---|---|
| 12 | Tech Stack | Recommended |
| 13 | Architecture | Conditional |
| 14 | Project Structure | Recommended for code repositories |
| 15 | API / Interface Reference | Conditional |

## D. Getting started

| # | Section | Priority |
|---:|---|---|
| 16 | Requirements | Conditional |
| 17 | Installation / Setup | Required for installable projects |
| 18 | Configuration | Conditional |
| 19 | Usage Guide | Required when interaction is not self-explanatory |
| 20 | Examples | Recommended |

## E. Trust and lifecycle

| # | Section | Priority |
|---:|---|---|
| 21 | Testing / Quality | Recommended for software |
| 22 | Deployment / Release | Conditional |
| 23 | Security & Privacy | Conditional; essential when data/access is involved |
| 24 | Limitations | Recommended |
| 25 | Roadmap | Optional |
| 26 | Troubleshooting | Recommended for non-trivial projects |
| 27 | FAQ | Optional |

## F. Community and legal information

| # | Section | Priority |
|---:|---|---|
| 28 | Contributing | Conditional |
| 29 | Support / Contact | Recommended |
| 30 | License | Required when a license applies or is declared |
| 31 | Acknowledgements / Credits | Required for attribution |

**Priority definitions**
- **Required:** Include unless clearly inapplicable.
- **Conditional:** Include when the project has that capability or concern.
- **Recommended:** Include when it materially helps readers.
- **Optional:** Include only when it adds value.

For small projects, combine related sections. Do not make a README unnecessarily long.


## Universal presentation requirement

Every README created under this standard must be **modern, advanced, attractive, information-rich, and feature-complete for its project type**. This is a default quality requirement, not permission to add irrelevant decoration or unsupported claims.

- **Modern:** Use a current, polished GitHub Markdown presentation with a clear visual hierarchy and a strong opening.
- **Advanced:** Include the technical depth appropriate to the project, such as architecture, workflows, integrations, configuration, API references, or deployment details.
- **Attractive:** Use a balanced combination of headings, concise paragraphs, tables, badges, screenshots, diagrams, and carefully chosen icons or emoji where they improve scanning.
- **Information-rich:** Explain the project's purpose, audience, real capabilities, setup, usage, technical design, limitations, and support needs.
- **Feature-complete:** Document all relevant implemented features and important user/developer workflows; do not omit significant capabilities merely to keep the README short.
- **Project-specific:** Adapt the structure, examples, visual style, and depth to the actual repository. Avoid generic filler and unnecessary sections.
- **Readable everywhere:** Keep the layout usable on GitHub desktop and mobile. Avoid excessively wide tables, oversized badge rows, huge images, and decorative clutter.
- **Evidence-led:** Attractive presentation must never take priority over factual accuracy. Clearly distinguish implemented, experimental, and planned functionality.

### Recommended visual hierarchy

1. **Hero area:** Project name, concise tagline, short description, relevant logo/banner, and primary links.
2. **At-a-glance:** A compact set of relevant status/technology/platform badges or key facts.
3. **Visual preview:** Current screenshots, GIFs, video, or a diagram when they materially help.
4. **Feature overview:** Grouped features with concise explanations and availability labels.
5. **Practical guide:** Installation, configuration, quick start, examples, and common workflows.
6. **Technical reference:** Architecture, project structure, integrations, API/commands, and deployment as applicable.
7. **Trust and support:** Security, privacy, limitations, troubleshooting, contribution, license, and credits as applicable.

### Design quality rules

- Use a consistent heading hierarchy and predictable navigation.
- Use badges sparingly and only when their claims can be verified.
- Prefer real project screenshots and original assets over generic stock visuals.
- Use tables for compact comparisons/reference data, not for long prose.
- Use collapsible sections only for genuinely secondary or lengthy details; keep essential setup and safety information visible.
- Use Mermaid or an original diagram when it makes architecture or workflows easier to understand.
- Provide alt text for meaningful images and avoid relying on colour alone.
- Ensure every visual asset is relevant, optimized, correctly linked, and verified.
- Do not add fake statistics, decorative status indicators, fabricated ratings, or placeholder screenshots.

---

# 4. Project Identity and Opening

The opening should quickly answer:

- What is the project called?
- What does it do?
- Who is it for?
- What problem does it address?
- What should the reader do next?

### Rules

- Put the project name near the top.
- Use an official logo only when it exists and is approved for public use.
- Write a specific tagline; avoid unsupported superlatives.
- Explain the purpose in one or two sentences.
- Place the primary demo, download, documentation, or installation link near the top.
- Avoid excessive badges and promotional text.

### Reusable template

```markdown
<div align="center">

# [PROJECT NAME]

### [Short, specific project tagline]

[One- or two-sentence description of what it does and who it helps.]

[Website](PROJECT_URL) · [Demo](DEMO_URL) ·
[Documentation](DOCS_URL) · [Download](DOWNLOAD_URL)

[Relevant badge] [Relevant badge]

</div>
```

Remove irrelevant links and replace every placeholder before publishing.

---

# 5. AI-First Creation and Asset Production

**Mandatory rule:** If a project requires a new asset, visual, diagram, or supporting creative component, use suitable AI tools to create the actual deliverable whenever possible. Do not leave avoidable placeholders or merely tell the user how to create it.

## Assets AI should create when needed

Examples include:

- Animated GIFs and short demo animations.
- SVG illustrations, icons, logos, and diagrams.
- Animated or interactive SVGs when technically appropriate.
- Banners, hero graphics, backgrounds, and promotional visuals.
- UI illustrations, onboarding graphics, and visual guides.
- Architecture diagrams, flowcharts, and infographics.
- Documentation screenshots or original explanatory graphics.
- Other project-specific visual or media assets explicitly required by the task.

These are examples, not a requirement to add unnecessary decoration. Create only assets that improve the project or are requested.

## AI asset production rules

1. **Create, don't just suggest:** When the task requires an asset and an appropriate AI tool is available, generate the asset rather than leaving a TODO.
2. **Match the project:** Follow the project's brand, audience, dimensions, format, design system, and accessibility needs.
3. **Deliver actual files:** Provide the usable output file or source when required; a written description alone is not a completed asset.
4. **Prefer editable formats:** Use SVG or other editable/vector formats for diagrams and scalable graphics when appropriate.
5. **Make animation functional:** If a live or animated visual is requested, create a working animation (such as animated GIF, SVG animation, or CSS animation). Never present a static image as animated.
6. **Integrate assets:** Use sensible filenames, folders, relative paths, and references in the code or documentation.
7. **Optimize:** Consider file size, resolution, responsive behaviour, loading performance, and accessibility.
8. **Respect rights:** Create original designs. Do not reproduce protected logos, characters, or distinctive copyrighted artwork without authorization.
9. **Verify:** Confirm generated files exist, open correctly, and use the intended format before linking to or claiming delivery.
10. **Be transparent:** If an asset cannot be generated, integrated, or verified with available tools, state what remains incomplete. Never claim work that was not done.

## Asset checklist

- [ ] Required assets have been created where suitable AI tools are available.
- [ ] Actual usable files are included or delivered.
- [ ] File formats match the intended use.
- [ ] Requested animations function as described.
- [ ] Assets are optimized and accessible.
- [ ] Paths and references work in the target project.
- [ ] No unauthorized third-party artwork or branding is used.
- [ ] No uncreated asset is described as complete.

---

# 6. Mandatory Creator Credit and Attribution

Unless the project owner explicitly instructs otherwise, every project deliverable must give clear, consistent credit to **@ABsUP**.

## Standard credit

Use this wording by default:

**Created By : @ABsUP**

Where a clickable profile link is appropriate, use an official profile URL confirmed by the project owner. Never guess or invent a profile URL.

## Where to include credit

Include credit in relevant locations, as appropriate:

- README `Author`, `Creator`, or `Credits` section.
- Website or application footer / About page.
- Project documentation and landing pages.
- Standalone generated documents, templates, and demos.
- Generated media credits when a visible credit is appropriate.

A clear project-level credit is sufficient for an application; do not force visible credit into every UI component if it harms usability. Standalone assets and documents should retain attribution where practical.

## Attribution rules

1. Preserve the exact handle `@ABsUP`.
2. Do not change it to `@ABsUPs` or another spelling.
3. Do not claim @ABsUP personally authored third-party dependencies or other people's contributions.
4. Credit contributors, libraries, datasets, and asset creators accurately.
5. Preserve third-party license notices and attribution requirements.
6. If the user explicitly requests a different credit arrangement for a specific project, follow that instruction for that project.

### Reusable Markdown credit block

```markdown
## Credits

**Created By : @ABsUP**

Thanks to all contributors and the creators of the tools and
open-source projects that make this project possible.
```

Adapt the acknowledgement to actual contributors and dependencies. Do not imply that contributors exist if none are known.

---

# 7. Demo, Screenshots, and Media

Use visuals when they help readers understand or evaluate the project.

- Show the real, current product or output.
- Prefer screenshots for static interfaces.
- Use a short GIF or video when motion or workflow matters.
- Add meaningful alt text and captions where useful.
- Compress media without making details unreadable.
- Keep image paths stable and accessible.
- Confirm each asset loads from the target branch.
- Remove personal, confidential, or secret information from screenshots.
- Do not use misleading mockups as proof of implemented functionality.

If no demo exists, say so or omit the section. Never invent a live demo.

---

# 8. Links, Navigation, and Badges

### Links
- Use descriptive labels, not “click here”.
- Prefer official and stable destinations.
- Check links before publishing.
- Avoid private dashboards and temporary URLs.
- Do not label a planned route as live.
- Link to detailed documentation instead of duplicating large manuals.

### Badges
Use only meaningful, verifiable badges: release, build/test status, deployment, license, or verified compatibility. Never imply a fabricated release, passing build, uptime, certification, or test coverage. Badge URLs and workflow names must match the actual project.

---

# 9. Features and Capability Status

Group features by user task or system area. Explain what each feature enables.

| Label | Meaning |
|---|---|
| `Available` | Implemented and usable in the current published version |
| `Experimental` | Implemented but incomplete, unstable, or subject to change |
| `Planned` | Intended for future work; not available yet |
| `Deprecated` | Still present but no longer recommended |
| `Unsupported` | Explicitly not supported |

State platform and version limitations. Distinguish automatic behaviour from optional configuration. Never describe planned functionality as already working.

---

# 10. Platform and Compatibility

Use a matrix when support differs by environment.

| Platform / Environment | Status | Version / Package | Notes |
|---|---|---|---|
| [Environment] | Verified status | Actual supported version | Relevant limitation |

Only list tested or officially supported environments. Separate “builds successfully” from “fully supported”. Mark planned support as `Planned`. For APIs and libraries, use runtime, language, framework, or dependency compatibility instead.

---

# 11. Tech Stack and Dependencies

List technologies actually used and explain their roles.

| Layer / Area | Technology | Purpose |
|---|---|---|
| Interface | [Technology] | [Role] |
| Core logic | [Technology] | [Role] |
| Data / Storage | [Technology] | [Role] |
| External services | [Technology] | [Role] |
| Build / Testing | [Technology] | [Role] |
| Hosting / Deployment | [Technology] | [Role] |

Do not list unused technologies. Distinguish required dependencies from optional integrations.

---

# 12. Architecture and Project Structure

Include architecture when readers need to understand components, trust boundaries, data flow, or deployment.

### Diagram rules
- Show meaningful components and relationships.
- Use accurate names and data/control flow.
- Mark external services and trust boundaries where relevant.
- Keep diagrams readable on narrow screens.
- Update diagrams when implementation changes.
- Create original diagrams with AI or diagram tooling when a diagram is needed; do not leave a placeholder.

Example template (replace with the actual architecture):

```mermaid
flowchart TD
    USER[User / Caller] --> CLIENT[Client or Entry Point]
    CLIENT --> CORE[Application Core]
    CORE --> SERVICE[Service Layer]
    SERVICE --> DATA[(Storage)]
    SERVICE --> EXT[External Dependency]
```

### Project tree rules
Show important folders and files only. Explain each meaningful item. Exclude generated output, caches, dependencies, and irrelevant files. The tree must match the target branch.

```text
project/
├── src/              # Main source code
├── tests/            # Automated tests
├── docs/             # Documentation and media
├── .github/          # Repository automation
├── README.md         # Project overview
└── LICENSE           # License, if applicable
```

---

# 13. Requirements, Installation, and Setup

Installation instructions should let a new user reach a working state without guessing.

Document relevant prerequisites: operating system, runtime, language/framework version, package manager, external services, accounts, permissions, and hardware requirements where meaningful.

### Rules
1. Start from a clean checkout or state the assumed directory.
2. Use commands tested against the documented version.
3. Separate instructions when platforms differ.
4. Explain required configuration before first run.
5. Provide a verification step.
6. Explain where to get help if setup fails.
7. Warn clearly before destructive commands.

Example template (replace placeholders with tested commands):

```bash
git clone [REPOSITORY_URL]
cd [PROJECT_DIRECTORY]
[INSTALL_COMMAND]
[CONFIGURATION_STEP]
[RUN_OR_BUILD_COMMAND]
```

---

# 14. Configuration and Secrets

- List required and optional settings.
- Explain each variable's purpose and format.
- State safe defaults where available.
- Explain behaviour when optional configuration is absent.
- Use placeholders in examples.
- Explain where secrets should be configured in the host or CI platform.
- Never commit real credentials, tokens, private keys, passwords, signing files, or certificates.

Example only:

```dotenv
APP_ENV=development
PUBLIC_API_URL=https://example.invalid
OPTIONAL_SERVICE_TOKEN=replace-with-your-own-value
```

Use the actual variable names and formats defined by the project.

---

# 15. Usage Guide and Examples

Help the reader complete one common task.

- Start with the simplest successful workflow.
- Show exact commands, inputs, or UI actions.
- Explain important options and expected output.
- Include common use cases.
- State whether an account, permission, or external service is required.
- Mention limitations and common failure cases.

For APIs, SDKs, and libraries, include a minimal code example. For visual applications, explain the first-run flow. For bots and CLI tools, document commands, arguments, permissions, and responses.

---

# 16. Testing and Quality Assurance

For software projects, explain how correctness is checked: unit, integration, end-to-end, lint, formatting, type checking, build, accessibility, or security checks as relevant.

Document actual commands and required environment. Do not claim coverage, test success, or production readiness without evidence.

---

# 17. Deployment and Releases

When a project is deployed or distributed, explain supported targets, build/release process, required permissions and configuration, artifact locations, automation, and how to identify a stable release.

Document only workflows and targets that exist. Never expose secret values or sensitive infrastructure details.

---

# 18. Security and Privacy

- Never publish credentials, tokens, passwords, private keys, signing materials, or private user data.
- Explain what data is collected, stored, processed, or synchronized when known.
- Distinguish optional account features from anonymous or local use.
- Describe permissions and external services that affect users.
- Link to the actual privacy policy when available.
- Provide a responsible security-reporting route where possible.
- Avoid publishing sensitive logs, exploit details, internal addresses, or operational metadata.
- Do not promise “fully secure”, “unhackable”, or “zero data collection” without evidence.

State only what has been verified.

---

# 19. Limitations, Roadmap, and Troubleshooting

### Limitations
Document constraints that may affect a user's decision: unsupported platforms/formats, performance constraints, external service dependencies, rate limits, quotas, experimental functionality, or compatibility gaps.

### Roadmap
Link to the maintained roadmap. Separate completed, in-progress, and planned work. Do not promise delivery dates without a committed plan.

### Troubleshooting
For each common issue, provide:
1. **Symptom:** What the user sees.
2. **Cause:** Confirmed or likely reason.
3. **Resolution:** Steps to investigate or fix it.
4. **Further help:** Relevant issue or documentation link.

Do not present guesses as confirmed causes.

---

# 20. FAQ, Support, and Community

Include recurring questions and concise answers. Provide the appropriate public support route: issue tracker, discussion forum, community chat, support email, or documentation page.

Do not publish private contact details without permission. Remind users to remove secrets and personal data from logs before sharing them.

---

# 21. Contribution, License, and Credits

### Contribution
If contributions are welcome, explain how to report bugs, request features, submit changes, run tests, and follow project conventions. Do not claim pull requests are accepted unless they are.

### License
Use the license actually present in the repository or project. Link to the license file or official terms. Do not infer a license from public availability. If no license is declared, do not imply reuse is permitted.

### Credits
Attribute maintainers, contributors, libraries, datasets, and assets accurately. Follow third-party license terms. Always include the standard @ABsUP credit unless explicitly overridden by the project owner.

---

# 22. Writing and Formatting Standard

| Area | Standard |
|---|---|
| Language | Choose the language most useful to the intended audience; be consistent |
| Tone | Clear, respectful, factual, helpful |
| Headings | Descriptive and consistently nested |
| Paragraphs | Short; one main idea each |
| Lists | Use for steps and concise details |
| Tables | Use for structured reference information |
| Code blocks | Specify language where possible |
| Emojis | Optional; sparing and consistent |
| Images | Relevant, accessible, current |
| Terminology | Consistent throughout |
| Claims | Verifiable and qualified |
| Length | No longer than needed |

Avoid excessive decoration, repeated information, huge badge collections, vague promotional language, and walls of text.

---

# 23. Maintenance and Versioning

Review the README when features, workflows, platforms, prerequisites, configuration, dependencies, repository structure, APIs, CI/CD, URLs, security, privacy, licensing, or contribution policy change.

At each meaningful release:
1. Check that documentation matches the released version.
2. Test installation and primary usage instructions.
3. Verify links, images, and badges.
4. Remove obsolete instructions.
5. Update compatibility and known limitations.
6. Review the rendered README on desktop and mobile.

---

# 24. Universal README Quality Scorecard

Score the README against the needs of its project. Mark genuinely inapplicable categories as N/A and explain or redistribute unused points rather than penalizing a project for not having a particular feature.

| Category | Maximum points |
|---|---:|
| Project identity and purpose | 8 |
| Audience, problem, and solution | 8 |
| Features and capability accuracy | 10 |
| Modern visual presentation and information hierarchy | 10 |
| Demo, visuals, and navigation | 8 |
| Installation and first-use experience | 15 |
| Technical details and architecture | 10 |
| Compatibility and limitations | 5 |
| Security, privacy, and trust | 10 |
| Links, formatting, and accessibility | 6 |
| Maintenance, support, and contribution | 5 |
| License and attribution | 5 |
| **Total** | **100** |

| Score | Rating | Action |
|---:|---|---|
| 90–100 | Excellent | Ready to publish; keep maintained |
| 80–89 | Strong | Fix small gaps |
| 70–79 | Acceptable | Improve important reader journeys |
| 50–69 | Needs work | Revisit structure and accuracy |
| Below 50 | Incomplete | Rebuild the documentation foundation |

**Critical blockers override the score:** exposed secrets, fabricated claims, unsafe instructions, misleading license information, or broken primary installation/download links must be fixed before publication.

---

# 25. Final Publication Checklist

## Project understanding
- [ ] Name and purpose are immediately clear.
- [ ] Intended audience is identifiable.
- [ ] Features match current implementation.
- [ ] Planned and experimental items are labelled.

## Modern design and completeness
- [ ] README has a polished, modern opening and clear visual hierarchy.
- [ ] Content is information-rich and covers all relevant project capabilities.
- [ ] Technical depth matches the project's complexity and audience.
- [ ] Visuals, badges, tables, and icons are useful rather than decorative filler.
- [ ] Layout remains readable on GitHub desktop and mobile.

## Demo and navigation
- [ ] Primary demo, download, or documentation link is easy to find.
- [ ] Screenshots and media are current.
- [ ] Images have useful alt text.
- [ ] Links and badges work.
- [ ] No private or temporary destinations are exposed.

## Setup and usage
- [ ] Prerequisites are listed.
- [ ] Setup commands have been tested.
- [ ] Configuration is documented safely.
- [ ] A new user can complete the first workflow.
- [ ] Examples match actual behaviour.

## Technical accuracy
- [ ] Tech stack reflects actual dependencies.
- [ ] Architecture and project tree match implementation.
- [ ] Compatibility statements are verified.
- [ ] Tests and CI/CD instructions match real scripts/workflows.
- [ ] Limitations are disclosed where important.

## AI assets and attribution
- [ ] Required original assets were AI-created where appropriate and possible.
- [ ] Actual usable files are delivered and integrated when required.
- [ ] Requested animations work as described.
- [ ] Asset paths and formats are verified.
- [ ] Creator credit **Created By : @ABsUP** is present.
- [ ] Other contributors and third-party licenses are credited correctly.

## Trust and maintenance
- [ ] No secrets or private data are exposed.
- [ ] Security and privacy statements are evidence-based.
- [ ] License and credits are accurate.
- [ ] Support routes are current.
- [ ] Markdown preview is checked on GitHub.
- [ ] README is readable on desktop and mobile.

---

# 26. Reusable AI Project Creation Workflow

Use this workflow whenever creating, improving, or documenting a project.

1. **Inspect:** Review the actual repository, files, workflows, release assets, and existing documentation.
2. **Identify:** Determine project type, audience, and primary user journey.
3. **Verify:** Confirm features, commands, platform support, dependencies, links, and license from reliable evidence.
4. **Plan:** Select relevant documentation sections and identify any assets/components that must be created.
5. **Create:** Use suitable AI tools to create required original assets, such as GIFs, animated SVGs, diagrams, illustrations, banners, icons, and other requested components.
6. **Integrate:** Add the actual files to appropriate project locations and connect them to code/documentation when requested.
7. **Design:** Give the README a modern, attractive, information-rich visual hierarchy suited to the project's identity and audience.
8. **Document:** Write the README, setup instructions, examples, and technical explanations; cover all relevant implemented features.
9. **Validate:** Test commands where possible; check links, images, badges, animations, file formats, and Markdown rendering.
10. **Attribute:** Include **Created By : @ABsUP** and preserve all other required attributions.
11. **Review:** Apply the quality scorecard and publication checklist.
12. **Deliver:** Provide the complete files and clearly identify anything not completed or verified.
13. **Maintain:** Update documentation and assets as the project changes.

### Information to collect

- Project name and repository
- Project type and intended audience
- Main problem and solution
- Implemented features
- Demo, website, and download links
- Supported platforms and versions
- Actual tech stack and dependencies
- Installation and run commands
- Configuration and external services
- Architecture and important folders
- Tests and automation workflows
- Security, privacy, and license
- Maintainer, support, and contribution details
- Required visual/media assets and desired formats

If information cannot be verified, mark it unknown, omit it, or ask the maintainer. Never fill gaps with invented details.

---

# 27. Copy-Ready AI Instruction for Any Project

Copy this prompt when asking an AI assistant to create or improve any project:

> **Task:** Inspect the supplied project and create or improve it using the Universal README & Project Documentation Standard.
>
> **Requirements:**
> 1. Identify the project type, intended audience, and main user journey.
> 2. Inspect available source files and documentation. Use evidence, not assumptions.
> 3. Preserve accurate existing information and terminology.
> 4. Verify features, commands, dependencies, platforms, workflow names, links, and license wherever possible.
> 5. Select only relevant README sections; do not force irrelevant sections into the document.
> 6. Put project identity, concise purpose, and primary next action near the top.
> 7. Create required original assets with suitable AI tools whenever possible. This includes requested GIFs, animated visuals, SVGs, diagrams, illustrations, banners, icons, and other project graphics.
> 8. Deliver actual usable files and integrate them into the project when required. Do not leave avoidable TODO placeholders or merely tell the user how to create the assets.
> 9. Use functional animation when animation is requested. Never present a static image as a live or animated asset.
> 10. Optimize and verify generated assets. State clearly what could not be created, integrated, or verified.
> 11. Clearly label implemented, experimental, planned, deprecated, and unsupported capabilities.
> 12. Never invent facts, URLs, commands, metrics, compatibility, test results, security guarantees, or contributor credits.
> 13. Never expose secrets, credentials, private data, or sensitive operational information.
> 14. Include the creator credit **Created By : @ABsUP** in the README and relevant project-level credits/footer/documentation. Preserve other required attributions.
> 15. Make the README modern, advanced, attractive, information-rich, and feature-complete for the actual project.
> 16. Use a polished visual hierarchy, relevant visuals, useful navigation, and a consistent design; keep it readable on desktop and mobile.
> 17. Keep writing professional, accessible, and project-specific. Avoid generic filler and decorative clutter.
> 18. Check Markdown, links, images, badges, code examples, generated files, and asset references before finalizing.
> 19. Apply the quality scorecard and list unresolved verification gaps.
>
> **Deliverables:** Provide the complete README in Markdown and all requested generated assets or project files. Summarize significant changes, identify anything that still needs confirmation, and never claim to have created, tested, integrated, or committed something unless that action actually occurred.

---

<div align="center">

**UNIVERSAL README & PROJECT DOCUMENTATION STANDARD**

*One standard. Any project. AI-first creation. Clear attribution.*

**Version 3.3**

**Created By : @ABsUP**

</div>
