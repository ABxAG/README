# Universal README & Project Documentation Standard
## Version 3.0 · Reusable Rules for Any Software or Digital Project

> **Purpose:** A project-independent standard for creating clear, accurate, useful, accessible, and maintainable README files and project documentation.

**Applies to:** Websites, web applications, mobile apps, desktop software, APIs, libraries, SDKs, command-line tools, bots, automation, serverless systems, infrastructure projects, data projects, games, and open-source repositories.

**Core rule:** Adapt the structure to the project. Do not force irrelevant sections into a README.

---

# 1. Mission and Principles

A README is the front door to a project. It should help the right reader quickly understand what the project does, decide whether it is relevant, try it, install it, use it, or contribute to it.

Every README must follow these principles:

1. **Clarity:** Explain the project in language its intended audience understands.
2. **Accuracy:** Describe what exists today, not what is merely planned.
3. **Usability:** Give readers a clear next step.
4. **Reproducibility:** Setup and usage instructions should work as written.
5. **Discoverability:** Make demos, downloads, documentation, and support easy to find.
6. **Security:** Never expose credentials, private data, or sensitive operational details.
7. **Accessibility:** Keep content readable and meaningful without relying only on colour or images.
8. **Maintainability:** Update documentation when the project changes.
9. **Proportionality:** Match the README's length and depth to the project's complexity.
10. **Evidence:** Back important claims with working links, tests, screenshots, or source documentation where practical.

**Accuracy is more important than visual polish.** Never invent features, metrics, compatibility, performance, uptime, security guarantees, user counts, or release information.

---

# 2. Choose the README Type

Before writing, identify the project's primary purpose and audience. A project may fit more than one category.

| Project type | Primary reader | Most important README content |
|---|---|---|
| Website / Web app | Visitors and developers | Live demo, screenshots, features, setup |
| Mobile app | Users and developers | Platform support, screenshots, install, permissions |
| Desktop software | Users and developers | Downloads, OS support, installation, usage |
| API / Backend | Integrators and developers | API purpose, authentication, endpoints, examples |
| Library / SDK | Developers | Installation, compatibility, API examples, versioning |
| CLI tool | Terminal users | Install, commands, options, examples |
| Bot / Automation | Operators and users | Capabilities, commands, setup, permissions, hosting |
| Serverless / Infrastructure | Operators and developers | Architecture, deployment, configuration, cost/security notes |
| Data / ML project | Analysts and researchers | Dataset provenance, methodology, environment, reproducibility |
| Game / Interactive project | Players and developers | Gameplay/demo, controls, requirements, builds |
| Documentation / Content project | Readers and contributors | Scope, navigation, contribution, license |

If the project has several audiences, put the most common user journey first and link to deeper role-specific documentation.

---

# 3. Universal README Structure

Use the following as a section library, not a mandatory fixed-length template. Include sections that help the project's audience. Omit sections that do not apply.

## A. First impression

| Order | Section | Priority | Purpose |
|---:|---|---|---|
| 01 | Project Identity | Required | Name and concise description |
| 02 | One-line Summary | Required | What it does and why it exists |
| 03 | Status / Badges | Optional | Relevant release, build, license, or support status |
| 04 | Demo / Preview | Recommended | Show the real project in action |
| 05 | Live Link / Download | Conditional | Try, install, or obtain the project |
| 06 | Quick Navigation | Optional | Help readers reach important sections |

## B. Understanding the project

| Order | Section | Priority | Purpose |
|---:|---|---|---|
| 07 | About | Recommended | Context, audience, and scope |
| 08 | Problem & Solution | Recommended | Need addressed and approach |
| 09 | Features | Required | Verified capabilities |
| 10 | Platform / Compatibility | Conditional | Supported environments |
| 11 | Use Cases | Optional | Typical ways to use the project |

## C. Technical information

| Order | Section | Priority | Purpose |
|---:|---|---|---|
| 12 | Tech Stack | Recommended | Technologies and their roles |
| 13 | Architecture | Conditional | Main components and interactions |
| 14 | Project Structure | Recommended for code repositories | Important folders and files |
| 15 | API / Interface Reference | Conditional | Public interfaces, commands, routes, or schemas |

## D. Getting started

| Order | Section | Priority | Purpose |
|---:|---|---|---|
| 16 | Requirements | Conditional | Prerequisites and supported versions |
| 17 | Installation / Setup | Required for installable projects | Reproducible setup |
| 18 | Configuration | Conditional | Settings, environment variables, secrets |
| 19 | Usage Guide | Required when interaction is not self-explanatory | First successful workflow |
| 20 | Examples | Recommended | Common tasks and expected results |

## E. Trust and project lifecycle

| Order | Section | Priority | Purpose |
|---:|---|---|---|
| 21 | Testing / Quality | Recommended for software | How correctness is checked |
| 22 | Deployment / Release | Conditional | Build, publish, and deployment process |
| 23 | Security & Privacy | Conditional; essential when data or access is involved | Data handling and safe reporting |
| 24 | Limitations | Recommended | Known constraints and unsupported cases |
| 25 | Roadmap | Optional | Future plans, clearly labelled |
| 26 | Troubleshooting | Recommended for non-trivial projects | Known issues and fixes |
| 27 | FAQ | Optional | Repeated questions |

## F. Community and legal information

| Order | Section | Priority | Purpose |
|---:|---|---|---|
| 28 | Contributing | Conditional | How to participate |
| 29 | Support / Contact | Recommended | Where to get help |
| 30 | License | Required when a license applies or is declared | Actual usage terms |
| 31 | Acknowledgements / Credits | Conditional | Accurate attribution |

**Priority definitions**

- **Required:** Include for every project unless there is a clear reason it cannot apply.
- **Conditional:** Include when the project has that capability or concern.
- **Recommended:** Include when it materially helps readers.
- **Optional:** Include only when it adds value.

Do not create empty headings or filler sections.

---

# 4. Project Identity and Summary

The opening area should answer these questions quickly:

- What is the project called?
- What does it do?
- Who is it for?
- What problem or need does it address?
- What should the reader do next?

### Rules

- Put the project name near the top.
- Use an official logo only when one exists and is approved for public use.
- Write a specific tagline; avoid unsupported superlatives.
- Explain the main purpose in one or two sentences.
- Place the primary demo, download, documentation, or installation link near the top.
- Do not overload the opening with badges or promotional text.

### Reusable opening template

```markdown
<div align="center">

# [PROJECT NAME]

### [Short, specific project tagline]

[One- or two-sentence description of what it does and who it helps.]

[Website](PROJECT_URL) ·
[Demo](DEMO_URL) ·
[Documentation](DOCS_URL) ·
[Download](DOWNLOAD_URL)

[Relevant badge] [Relevant badge] [Relevant badge]

</div>
```

Remove links and badges that do not apply. Replace every placeholder before publishing.

---

# 5. Demo, Screenshots, and Media

Use visual assets when they help a reader understand or evaluate the project.

### Rules

1. Show the real, current product or output.
2. Prefer a clear screenshot for static interfaces.
3. Use a short GIF or video when motion or a workflow matters.
4. Add meaningful alt text to images.
5. Add captions when context is not obvious.
6. Compress media without making important details unreadable.
7. Keep image paths stable and accessible.
8. Confirm every asset loads from the target branch.
9. Do not use misleading mockups as proof of implemented functionality.
10. Do not publish private, confidential, or personal information in screenshots.

### Media checklist

- [ ] Asset represents the current project.
- [ ] Asset is readable at common screen sizes.
- [ ] Alt text explains its purpose.
- [ ] File size is reasonable.
- [ ] Path or external URL works.
- [ ] Any visible personal or secret information is removed.
- [ ] Demo instructions explain what the reader should notice.

If no demo exists, say so or omit the section. Never invent a live demo.

---

# 6. Links, Navigation, and Badges

### Links

- Use descriptive labels such as `Installation Guide`, not `click here`.
- Prefer official, stable destinations.
- Check links before release.
- Avoid private dashboards, internal-only URLs, and temporary links.
- Do not describe a planned route as live.
- Keep the top-level navigation concise.
- Link to detailed documents instead of copying large manuals into the README.

### Badges

Use only badges that provide meaningful, verifiable information, for example:

- Current release or package version
- Build / test status
- Deployment status
- License
- Supported runtime or platform, when verified

Never use a badge that implies a fabricated release, passing build, uptime, test coverage, certification, or popularity. Badge URLs and workflow names must match the actual project.

---

# 7. Features and Capability Status

Group features by user task or system area. Describe what each feature enables, not just its name.

Use consistent labels where status matters:

| Label | Meaning |
|---|---|
| `Available` | Implemented and usable in the current published version |
| `Experimental` | Implemented but incomplete, unstable, or subject to change |
| `Planned` | Intended for future work; not available yet |
| `Deprecated` | Still present in some form but no longer recommended |
| `Unsupported` | Explicitly not supported |

### Feature writing rules

- State platform or version limitations.
- Distinguish automatic behaviour from optional configuration.
- Do not claim integrations work without testing or documentation.
- Avoid describing internal implementation as a user-facing benefit unless relevant.
- Link complex features to detailed guides.

---

# 8. Platform and Compatibility Matrix

Use a matrix when compatibility differs by environment.

| Platform / Environment | Status | Version / Package | Notes |
|---|---|---|---|
| [Environment A] | Verified status | Actual supported version | Relevant limitation |
| [Environment B] | Verified status | Actual package or access method | Relevant limitation |

### Rules

- List only tested or officially supported environments.
- Separate “builds successfully” from “fully supported”.
- State minimum versions when known.
- Identify architecture differences where relevant.
- Mark planned support as `Planned`.
- Update the table when support changes.

For APIs and libraries, replace platform rows with runtime, language, framework, or dependency compatibility.

---

# 9. Tech Stack and Dependencies

List technologies that are actually used and explain their role.

| Layer / Area | Technology | Purpose |
|---|---|---|
| Interface | [Technology] | [Role] |
| Core logic | [Technology] | [Role] |
| Data / Storage | [Technology] | [Role] |
| External services | [Technology] | [Role] |
| Build / Testing | [Technology] | [Role] |
| Hosting / Deployment | [Technology] | [Role] |

### Rules

- Do not list unused technologies.
- Distinguish direct dependencies from optional integrations.
- Mention important runtime requirements.
- Link to dependency or setup documentation where useful.
- Avoid implying that a service is mandatory when it is optional.

---

# 10. Architecture and Project Structure

Include an architecture section when readers need to understand system components, trust boundaries, data flow, or deployment.

### Diagram rules

- Show only meaningful components and relationships.
- Use accurate names and direction of data/control flow.
- Mark external services and trust boundaries when relevant.
- Avoid diagrams that imply features or connections that do not exist.
- Keep the diagram readable on narrow screens.
- Update it when the implementation changes.

Reusable Mermaid template:

```mermaid
flowchart TD
    USER[User / Caller] --> CLIENT[Client or Entry Point]
    CLIENT --> CORE[Application Core]
    CORE --> SERVICE[Service / Processing Layer]
    SERVICE --> DATA[(Storage)]
    SERVICE --> EXT[External Dependency]
```

This is an illustrative template, not a description of any specific project. Replace it with the real architecture or omit it.

### Project tree rules

- Show important directories and files only.
- Explain each important item with a short comment.
- Exclude generated output, caches, dependencies, and irrelevant files.
- Ensure the tree matches the target branch.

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

# 11. Requirements, Installation, and Setup

Installation instructions should let a new user reach a working state without guessing.

### Requirements

Document relevant prerequisites:

- Operating system or runtime
- Required language / framework version
- Package manager or build tools
- External services or accounts
- Hardware requirements, if meaningful
- Permissions or platform-specific requirements

### Installation rules

1. Start from a clean checkout or state the assumed directory.
2. Use commands tested against the documented project version.
3. Separate instructions when platforms differ.
4. Explain required configuration before the first run.
5. Provide a simple verification step.
6. Explain where to get help if setup fails.
7. Do not include destructive commands without clear warnings.

### Reusable setup template

```bash
# 1. Clone the repository
git clone [REPOSITORY_URL]
cd [PROJECT_DIRECTORY]

# 2. Install dependencies
[INSTALL_COMMAND]

# 3. Configure the project
[CONFIGURATION_COMMAND_OR_INSTRUCTION]

# 4. Run or build
[RUN_OR_BUILD_COMMAND]
```

This is a template. Replace every placeholder with commands that work for the project. Remove commands that do not apply.

---

# 12. Configuration and Secrets

Document configuration without disclosing sensitive values.

### Rules

- List required and optional settings.
- Explain the purpose and expected format of each variable.
- State safe defaults where they exist.
- Explain what happens when optional configuration is absent.
- Use placeholder values in examples.
- Explain where secrets should be configured in the relevant host or CI platform.
- Never commit real credentials, access tokens, private keys, passwords, signing files, or private certificates.

Example:

```dotenv
APP_ENV=development
PUBLIC_API_URL=https://example.invalid
OPTIONAL_SERVICE_TOKEN=replace-with-your-own-value
```

The example values are placeholders. Use the actual names and formats defined by the project.

---

# 13. Usage Guide and Examples

The reader should be able to complete one common task after following the README.

### Rules

- Start with the simplest successful workflow.
- Show exact commands, inputs, or UI actions.
- Explain important options and expected output.
- Include examples for common use cases.
- State whether an account, permission, or external service is required.
- Mention limitations and failure cases that affect normal use.

For APIs, SDKs, and libraries, include a minimal code example. For visual applications, include a short first-run path. For bots and CLI tools, document commands, arguments, permissions, and responses.

---

# 14. Testing and Quality Assurance

For software projects, explain how correctness is checked.

Include only relevant checks, such as:

- Unit tests
- Integration tests
- End-to-end tests
- Linting and formatting
- Type checking
- Build verification
- Accessibility checks
- Security or dependency scanning

Document the actual command and required environment. Do not claim coverage, test success, or production readiness without evidence.

Example:

```bash
[TEST_COMMAND]
[LINT_COMMAND]
[BUILD_COMMAND]
```

Replace placeholders with the project's real commands.

---

# 15. Deployment and Releases

When a project is deployed or distributed, explain:

- Supported deployment targets.
- Build and release process.
- Required permissions and configuration.
- Where published artifacts can be found.
- Whether releases are manual or automated.
- How users can identify a stable release.

Document only workflows and targets that exist. Do not expose secret values or internal infrastructure details.

---

# 16. Security and Privacy

Security and privacy information must be accurate and proportionate to the project.

- Never publish credentials, tokens, private keys, passwords, signing materials, or private user data.
- Explain what data is collected, stored, processed, or synchronized when known.
- Distinguish optional account features from anonymous or local usage.
- Describe permissions and external services that affect users.
- Link to the actual privacy policy when one exists.
- Provide a responsible security-reporting route when possible.
- Avoid publishing sensitive logs, exploit details, internal addresses, or operational metadata.
- Do not promise “fully secure”, “unhackable”, “zero data collection”, or similar guarantees without evidence.

For projects that do not process personal data, avoid making unsupported privacy claims. State only what has been verified.

---

# 17. Limitations, Roadmap, and Troubleshooting

### Limitations

Document important constraints that may affect a user's decision:

- Unsupported platforms or formats
- Known performance constraints
- External service dependencies
- Rate limits or quotas
- Experimental functionality
- Known compatibility gaps

### Roadmap

- Link to the maintained roadmap when available.
- Separate completed, in-progress, and planned work.
- Do not promise delivery dates without a committed plan.
- Avoid duplicating a long external roadmap.

### Troubleshooting

For each common issue, provide:

1. **Symptom:** What the user sees.
2. **Cause:** The confirmed or likely reason.
3. **Resolution:** Steps to investigate or fix it.
4. **Further help:** Relevant issue or documentation link.

Do not present guesses as confirmed causes.

---

# 18. FAQ, Support, and Community

### FAQ

Include questions that users repeatedly ask. Keep answers short and link to detailed instructions.

### Support

Provide the appropriate public channel:

- Issue tracker
- Discussion forum
- Community chat
- Support email
- Documentation page

Do not publish private contact details without permission. Explain what information to include in a useful support request and remind users to remove secrets and personal data from logs.

---

# 19. Contribution, License, and Credits

### Contribution

If contributions are welcome, explain:

- How to report a bug.
- How to request a feature.
- How to propose code or content changes.
- Required tests and style checks.
- Any contribution agreement or review expectations.

Do not claim that pull requests are accepted if the project does not accept them.

### License

- Use the license actually present in the repository or project.
- Link to the license file or official terms.
- Do not infer a license from public availability.
- If no license is declared, do not imply that reuse is permitted; clarify the project's current licensing status.

### Credits

- Attribute people, projects, libraries, datasets, and assets accurately.
- Follow the license and attribution terms of third-party materials.
- Do not imply endorsement or contribution without evidence.

---

# 20. Writing and Formatting Standard

| Area | Standard |
|---|---|
| Language | Use the language most useful to the intended audience; be consistent |
| Tone | Clear, respectful, factual, and helpful |
| Headings | Descriptive and consistently nested |
| Paragraphs | Short; one main idea per paragraph |
| Lists | Use for steps, options, and concise details |
| Tables | Use for structured comparisons and reference data |
| Code blocks | Specify a language where possible |
| Emojis | Optional; use sparingly and consistently |
| Images | Relevant, accessible, and current |
| Terminology | Use the same term for the same concept throughout |
| Claims | Verifiable and appropriately qualified |
| Length | No longer than needed to help the intended reader |

Avoid excessive decoration, repeated content, oversized badge collections, vague promotional language, and walls of text.

---

# 21. Maintenance and Versioning Rules

Review the README whenever any of the following changes:

- Features, workflows, or user experience
- Supported platforms, runtimes, or package formats
- Installation commands and prerequisites
- Configuration variables or external services
- Repository structure or key files
- Public APIs, commands, routes, or schemas
- CI/CD workflows and release procedures
- Hosting, download, or documentation URLs
- Security, privacy, permissions, or data handling
- License, authorship, or contribution policy

At each meaningful release:

1. Check that the README matches the released version.
2. Test installation and primary usage instructions.
3. Verify top-level links, images, and badges.
4. Remove obsolete instructions.
5. Update compatibility and known limitations.
6. Review the rendered README on desktop and mobile.

Use the repository's existing versioning and release policy. Do not invent a version number for the documentation unless the project chooses to maintain one.

---

# 22. Universal README Quality Scorecard

Score the README against the needs of its project. Mark genuinely inapplicable categories as N/A and redistribute or explain the unused points rather than penalizing the project for not having that feature.

| Category | Maximum points |
|---|---:|
| Project identity and purpose | 10 |
| Audience, problem, and solution | 10 |
| Features and capability accuracy | 10 |
| Demo, visuals, and navigation | 10 |
| Installation and first-use experience | 15 |
| Technical details and architecture | 10 |
| Compatibility and limitations | 5 |
| Security, privacy, and trust | 10 |
| Links, formatting, and accessibility | 5 |
| Maintenance, support, and contribution | 5 |
| License and attribution | 10 |
| **Total** | **100** |

### Suggested rating

| Score | Rating | Suggested action |
|---:|---|---|
| 90–100 | Excellent | Ready to publish; keep it maintained |
| 80–89 | Strong | Fix small gaps |
| 70–79 | Acceptable | Improve important reader journeys |
| 50–69 | Needs work | Revisit structure, accuracy, and setup |
| Below 50 | Incomplete | Rebuild the documentation foundation |

**Critical blockers override the score:** exposed secrets, fabricated claims, unsafe instructions, a misleading license, or broken primary installation/download links must be fixed before publication.

---

# 23. Final Publication Checklist

## Project understanding
- [ ] Project name and purpose are immediately clear.
- [ ] Intended audience is identifiable.
- [ ] The problem and solution are explained where useful.
- [ ] Features match the current implementation.
- [ ] Planned and experimental capabilities are labelled.

## Demo and navigation
- [ ] Primary demo, download, or documentation link is easy to find.
- [ ] Screenshots and media are current, if included.
- [ ] Images have meaningful alt text.
- [ ] Links and badges work.
- [ ] No private or temporary destinations are exposed.

## Setup and usage
- [ ] Prerequisites are listed.
- [ ] Setup commands have been tested.
- [ ] Configuration is documented safely.
- [ ] A new user can complete the first successful workflow.
- [ ] Examples match actual behaviour.

## Technical accuracy
- [ ] Tech stack reflects actual dependencies.
- [ ] Architecture and project tree match the implementation.
- [ ] Compatibility statements are verified.
- [ ] Tests and CI/CD instructions match real scripts and workflows.
- [ ] Limitations are disclosed where important.

## Trust and maintenance
- [ ] No secrets or private data are exposed.
- [ ] Security and privacy statements are evidence-based.
- [ ] License and credits are accurate.
- [ ] Support and contribution routes are current.
- [ ] Markdown preview has been checked on GitHub.
- [ ] README is readable on desktop and mobile.

---

# 24. Reusable README Creation Workflow

Use this workflow whenever creating or redesigning a README for a new project.

1. **Inspect:** Review the actual repository, files, workflows, release assets, and existing documentation.
2. **Identify:** Determine the project type, intended audience, and most common user journey.
3. **Verify:** Confirm features, commands, platform support, dependencies, links, and license from reliable project evidence.
4. **Select:** Choose only the relevant sections from the universal structure.
5. **Draft:** Write the opening summary, demo/navigation, user guidance, and technical documentation.
6. **Illustrate:** Add real screenshots, diagrams, and examples only where they improve understanding.
7. **Validate:** Test commands where possible; check links, images, badges, and Markdown rendering.
8. **Review:** Apply the quality scorecard and publication checklist.
9. **Publish:** Commit the README to the intended branch with a clear commit message.
10. **Maintain:** Revisit it whenever the project changes.

### Information to collect before drafting

- Project name and repository URL
- Project type and intended audience
- Main problem and solution
- Current implemented features
- Demo, website, and download links
- Supported platforms and versions
- Actual tech stack and dependencies
- Installation and run commands
- Configuration and external services
- Architecture and important folders
- Tests and automation workflows
- Security, privacy, and license information
- Maintainer, support, and contribution links

If information cannot be verified, mark it as unknown, omit it, or ask the maintainer. Never fill gaps with invented details.

---

# 25. Reusable Instruction for an AI README Assistant

Copy the instruction below when asking an AI assistant to create or improve a project's README.

> **Task:** Inspect the supplied project and create or improve its README using the Universal README & Project Documentation Standard.
>
> **Requirements:**
> 1. Identify the project type and intended audience before choosing the structure.
> 2. Inspect the available source files and project documentation. Use repository evidence rather than assumptions.
> 3. Preserve accurate existing information and terminology.
> 4. Verify features, commands, dependencies, platforms, workflow names, links, and license wherever the available sources permit.
> 5. Select only relevant README sections; do not force irrelevant sections into the document.
> 6. Put the project identity, concise purpose, and primary next action near the top.
> 7. Use real screenshots, demos, badges, and diagrams only when they are available and verified.
> 8. Make setup and first-use instructions reproducible.
> 9. Clearly label implemented, experimental, planned, deprecated, and unsupported capabilities.
> 10. Never invent facts, URLs, commands, metrics, compatibility, test results, security guarantees, or contributor credits.
> 11. Never expose secrets, credentials, private data, or sensitive operational information.
> 12. Keep the writing professional, concise, accessible, and mobile-friendly.
> 13. Check Markdown structure, image paths, links, badges, and code examples before finalizing.
> 14. Apply the Universal README Quality Scorecard and list any unresolved verification gaps.
>
> **Deliverables:** Provide the complete README in Markdown, summarize significant changes, identify anything that still needs confirmation, and do not claim to have committed changes unless a commit was actually made.

---

<div align="center">

**UNIVERSAL README & PROJECT DOCUMENTATION STANDARD**

*One standard. Any project. Clear, reliable documentation.*

**Version 3.0**

</div>
