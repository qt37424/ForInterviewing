# InterviewStudying — Documentation Specification

> **Status:** Draft for review  
> **Purpose:** Capture the requirements and decisions discussed so far, so they can be checked before implementation.  
> **Current direction:** A Markdown-based Documentation Website using VitePress, with source files hosted on GitHub and the generated site published through GitHub Pages.

---

## 1. Project goal and direction

### 1.1 Confirmed direction: Documentation Website

The goal is to turn the accumulated technical knowledge in the Excel workbook into a well-organized documentation repository and a website where the knowledge can be browsed and read comfortably.

The website should help readers:
- Browse knowledge by subject and topic.
- Read technical notes in a consistent structure.
- Search for concepts and topics.
- Switch between Vietnamese and English.
- Follow links between related concepts.
- Access the documentation through a published website.

This is a **Documentation Website**, not an Admin Website.

### 1.2 Out of scope for the current version

- No separate Admin Page.
- No CRUD interface for creating, editing, or deleting articles.
- No database-backed content management system.
- No automatic translation between Vietnamese and English.
- No implementation until the specification and source-content organization have been reviewed and approved.

The expected content-maintenance workflow is to add or edit Markdown files in the GitHub repository and update navigation configuration when needed.

---

## 2. Proposed technology

| Part | Proposed technology | Purpose |
|---|---|---|
| Documentation content | Markdown (`.md`) | Store the knowledge in portable, readable files |
| Documentation framework | VitePress | Render Markdown as a documentation website |
| Source repository | GitHub | Version and maintain Markdown, configuration, and project files |
| Website hosting | GitHub Pages | Publish the generated static website |

### 2.1 Expected content update and publishing workflow

1. Create or edit a Markdown file in the appropriate subject folder.
2. Update the VitePress sidebar/navigation configuration if the new page needs to appear in the navigation.
3. Preview or build the website.
4. Commit and push the changes to GitHub.
5. Deploy the generated website to GitHub Pages.

**Navigation consideration:** Adding a Markdown file does not necessarily make it appear automatically in the VitePress sidebar. The final approach must be selected: maintain the sidebar configuration manually or generate navigation from the documentation folders.

### 2.2 Why this approach was proposed

- Markdown keeps the knowledge independent from a specific website framework.
- GitHub provides version history and a familiar maintenance workflow.
- VitePress is designed for documentation built from Markdown.
- GitHub Pages can host the generated static site without a separate application server.

These are proposed technology choices, not completed implementation work.

---

## 3. Website structure and user experience

### 3.1 Home page — Knowledge Dashboard

The home page should serve as the entry point to the knowledge base.

Expected elements:
- Documentation title.
- Short introduction describing the knowledge base.
- Main subject/category links.
- Search entry point.
- Language selector for Vietnamese and English.

The home page should focus on helping readers discover and navigate topics rather than displaying all notes at once.

### 3.2 Documentation page

A typical topic page should provide:
- Sidebar or equivalent navigation for subjects and topics.
- Main content area rendering the Markdown article.
- Links to related topics.
- Previous/next navigation when useful.
- Language selector to open the corresponding page in the other language, when that translation exists.

### 3.3 General UI capabilities

| Capability | Expected behavior |
|---|---|
| Search | Search across documentation content |
| Language selector | Switch between Vietnamese and English |
| Theme | Light/dark theme option, subject to the selected VitePress configuration |
| Sidebar/navigation | Browse by subject and topic |
| Related topics | Navigate to connected concepts |
| Previous/next | Support sequential reading where appropriate |

The exact visual design, colors, typography, and responsive details have not yet been finalized.

---

## 4. Localization: Vietnamese and English

### 4.1 Required languages

The documentation is expected to support:
- Vietnamese (`vi`)
- English (`en`)

The proposed structure keeps language versions in separate folders while using matching topic paths where possible.

```text
docs/
├── vi/
│   └── Programming/
│       └── C-Cpp/
│           └── pointer.md
└── en/
    └── Programming/
        └── C-Cpp/
            └── pointer.md
```

Matching paths make it easier to connect a Vietnamese page to its English counterpart.

### 4.2 Language and terminology rules

- Explanations should use the selected language.
- Technical terms may remain in English when that is clearer or more conventional.
- Examples include `Pointer`, `Memory Layout`, `Inheritance`, `Polymorphism`, `Stack`, and `Heap`.
- Code, programming-language keywords, API names, identifiers, and standard syntax should remain unchanged.

### 4.3 Localization decisions still open

1. **Canonical/source language:** Should Vietnamese be the primary source language, English be the primary source language, or should each topic be allowed to start in either language?
2. **Missing counterpart:** If a page exists in one language but not the other, should the language selector show an unavailable-translation notice, or navigate to the other language's home/category page?
3. **Partial translation:** Can a partially translated page be published, or should a language version be considered available only when the full topic is translated?

VitePress supports locale-specific configuration and navigation, but it does not automatically translate Markdown. Each language version needs its own content.

---

## 5. Knowledge organization and folder structure

### 5.1 Organization principles

- Use a **subject-based folder structure**.
- Put incomplete or rough notes inside the subject folder they belong to.
- Do **not** create a separate `StudyNotes` folder.
- Split large worksheets into individual topic pages when appropriate.
- Avoid creating empty folders or pages solely to match a proposed structure.

The proposed structure is a starting point. The final classification of every worksheet and topic still needs review.

### 5.2 Proposed repository structure

```text
InterviewStudying/
├── README.md
├── package.json
├── .gitignore
└── docs/
    ├── .vitepress/
    │   └── config.mts
    ├── public/
    ├── vi/
    │   ├── index.md
    │   ├── Programming/
    │   │   ├── C-Cpp/
    │   │   ├── DotNET/
    │   │   ├── Python/
    │   │   └── NodeJS/
    │   ├── WebDevelopment/
    │   ├── SoftwareArchitecture/
    │   ├── Algorithms/
    │   ├── Networking/
    │   └── Database/
    └── en/
        ├── index.md
        ├── Programming/
        │   ├── C-Cpp/
        │   ├── DotNET/
        │   ├── Python/
        │   └── NodeJS/
        ├── WebDevelopment/
        ├── SoftwareArchitecture/
        ├── Algorithms/
        ├── Networking/
        └── Database/
```

Notes:
- `StudyNotes` is intentionally excluded.
- `docs/vi/` and `docs/en/` hold language-specific content.
- `docs/.vitepress/` holds VitePress configuration.
- `docs/public/` is reserved for static assets such as images and diagrams.
- Folder names and the final subject taxonomy remain open for review.
- Embedded may be a subfolder under Programming or a separate top-level subject; this has not been decided.

### 5.3 Initial workbook sheet review and candidate mapping

The workbook reviewed in the earlier discussion contained these sheets:

`Overview`, `C,C++`, `DotNETCore`, `PYTHON`, `Python_note`, `Architecture`, `DataBase`, `Embedded`, `BinarySearch`, `FindThePossibleMaxValue`, `NodeJS`, `WebDeveloper`, `Code_Temporary`, `CCNA`, `CCNA_Abbreviation`, `StudyNow`, `Definition`, and `Sheet5`.

The following mapping records the earlier preliminary review. It is **not yet a confirmed final classification**.

| Workbook sheet | Candidate destination | Preliminary observations |
|---|---|---|
| `Overview` | Main index / home-page planning | Appears to contain a knowledge index, including C++ topics |
| `C,C++` | Programming / C-Cpp | Relatively large and detailed; likely should be split into individual topic pages |
| `DotNETCore` | Programming / DotNET | Limited topics; includes .NET Framework vs .NET Core |
| `PYTHON` | Programming / Python | Includes class-related concepts such as access modifiers, static, abstract, and interface; some parts may need completion |
| `Python_note` | Programming / Python | Scattered notes, including class properties, Set/List/Tuple, string modification, Stack/Heap/Queue |
| `NodeJS` | Programming / NodeJS | Includes NodeJS vs ReactJS; needs consistent organization |
| `WebDeveloper` | WebDevelopment | Includes a Render article; larger topics may need splitting |
| `Architecture` | SoftwareArchitecture | Early notes include Platform, Singleton, Observer, and Sliding Window; content is not yet detailed |
| `DataBase` | Database | Short notes around MongoDB, SQL, and NoSQL |
| `Embedded` | Programming / Embedded, or a separate Embedded subject | Contains a State Machine note; final placement is open |
| `BinarySearch` | Algorithms | Contains a puzzle about 1000 bottles, 10 mice, and 24 hours; no solution was confirmed in the review |
| `FindThePossibleMaxValue` | Algorithms | Needs the original problem and intended approach checked; do not assume which known algorithm it represents |
| `CCNA` | Networking | Candidate source for networking concepts |
| `CCNA_Abbreviation` | Networking / Glossary | Glossary-style material that could link to detailed pages |
| `StudyNow` | Relevant subject folders / possible roadmap | Contains a study list, including Sliding Window and learning links; no `StudyNotes` folder should be created |
| `Sheet5` | To be reviewed | Contains material related to `PAYPALISHIRING`; intended structure needs confirmation |
| `Code_Temporary` | To be reviewed; possibly exclude | Appeared empty in the earlier review |
| `Definition` | To be reviewed; possibly exclude | Appeared empty in the earlier review |

Some sheets were identified as very small, incomplete, or rough. Their content should not be expanded by guessing. The mapping above should be checked against the workbook before migration.

---

## 6. Markdown article templates

Use a small set of repeatable templates. Not every section is mandatory; include sections that are useful for the specific topic.

### 6.1 Concept

Use for an individual technical concept, feature, data structure, or system concept.

```markdown
# Topic Name

## 1. Definition
Explain what the concept is.

## 2. Characteristics / How It Works
Describe its important properties or behavior.

## 3. Example
Provide an example, code snippet, diagram, or scenario when useful.

## 4. Real-world Applications
Explain where or why the concept is used in practice.

## 5. Pros & Cons
Describe advantages and limitations when relevant.

## 6. Related Topics
Link to other relevant documentation pages.
```

### 6.2 Comparison

Use when comparing technologies, concepts, or approaches.

```markdown
# Topic A vs Topic B

## 1. Overview
Briefly introduce the items being compared.

## 2. Key Differences
Compare important aspects in a table.

## 3. Code Examples
Add examples when they help explain the differences.

## 4. Advantages & Disadvantages
Describe strengths and limitations.

## 5. When to Use
Explain when each option is appropriate.

## 6. Related Topics
Link to related documentation pages.
```

### 6.3 Algorithm / Implementation

Use for algorithm problems, coding exercises, and implementation-focused notes.

```markdown
# Problem Name

## 1. Problem
Describe the problem and its input/output requirements.

## 2. Analysis
Explain the reasoning, constraints, and important observations.

## 3. Solution
Describe the proposed approach.

## 4. Implementation
Provide code and explain important parts.

## 5. Time & Space Complexity
Analyze time and memory complexity.

## 6. Real-world Applications
Add practical use cases if relevant.

## 7. Related Topics
Link to relevant algorithms or concepts.
```

Do not invent a solution or complexity if the source note does not provide enough information. Mark missing details for review.

### 6.4 Glossary

The glossary should support two complementary presentation styles.

#### A. Table View

Use a compact table for quick lookup:

| Term | Full Name | Abbreviation | Link Refer |
|---|---|---|---|
| Example term | Example full name | EX | [Detailed page](./example-term.md) |

Expected columns:
- `Term`
- `Full Name`
- `Abbreviation`
- `Link Refer`

`Link Refer` should point to a detailed page when one exists. Not every term in the table needs its own detail page.

#### B. Detail View

Use an individual Markdown page when a term needs a fuller explanation.

```markdown
# Term

## Full Name
The expanded name, if applicable.

## Definition
Explain the meaning of the term.

## Related Topics
Link to relevant concepts or glossary entries.
```

The table is for quick reference; detail pages provide additional context.

---

## 7. Internal links and topic relationships

- Use Markdown links to connect related topics.
- Prefer relative links where practical.
- Check links after moving or renaming files.
- Links should stay within the current language version when a corresponding page exists.
- Glossary table entries should link to detail pages when available.
- Use `Related Topics` sections to help readers continue learning.

The exact link and filename conventions should be finalized after the folder structure is approved.

---

## 8. Content migration principles

The Excel workbook is the starting source for the documentation.

The migration should preserve the user's original meaning and technical details. It should not silently replace the source notes with generic explanations.

Proposed rules:
1. Review each worksheet and identify its topics.
2. Confirm the destination subject for each topic.
3. Split large worksheets into individual Markdown pages where appropriate.
4. Apply the most suitable Concept, Comparison, Algorithm / Implementation, or Glossary template.
5. Preserve original examples, code, terminology, and important notes.
6. Improve formatting and organization without changing the intended meaning.
7. Mark unclear, incomplete, or missing information for review instead of inventing it.
8. Add links between related topics.
9. Create the second language version according to the localization decision.

### 8.1 Items that need special care

Based on the earlier review:
- Some sheets contain short reminders rather than complete explanations.
- `Architecture`, `DataBase`, and `Embedded` appear to contain early-stage notes.
- `BinarySearch` contains a puzzle without a confirmed solution.
- `FindThePossibleMaxValue` needs its original problem statement and intended approach checked before assigning a specific algorithm name.
- `Sheet5` contains `PAYPALISHIRING` material that needs to be understood before restructuring.
- Empty or temporary sheets should not automatically become published pages.

These observations are preliminary and should be verified during source review.

---

## 9. Proposed project phases

No implementation is included in this specification. The proposed sequence is:

### Phase 1 — Review the source workbook
- Review sheets and identify topics.
- Confirm topic-to-subject mapping.
- Identify duplicate, incomplete, temporary, or unclear notes.
- Decide what should be retained, merged, split, or excluded.

### Phase 2 — Finalize information architecture
- Confirm subject folders.
- Confirm folder and Markdown filename conventions.
- Confirm how Vietnamese and English pages map to each other.
- Choose the sidebar/navigation maintenance strategy.

### Phase 3 — Normalize content into Markdown
- Convert confirmed topics into Markdown.
- Apply the agreed templates.
- Preserve source meaning and code.
- Mark missing information for review.
- Add internal links.

### Phase 4 — Build the Documentation Website
- Set up VitePress.
- Configure Vietnamese and English locales.
- Create the home page.
- Configure navigation and sidebars.
- Enable search and theme options as appropriate.

### Phase 5 — Publish and validate
- Configure GitHub Pages deployment.
- Check Markdown rendering.
- Check internal links.
- Check language switching and missing translations.
- Check navigation and search.

---

## 10. Decisions confirmed so far

| Item | Current understanding |
|---|---|
| Product direction | Documentation Website |
| Source content format | Markdown |
| Documentation framework | VitePress |
| Source repository | GitHub |
| Hosting | GitHub Pages |
| Admin Page | Not required in the current scope |
| Content maintenance | Add/edit Markdown in the repository |
| Organization | Subject-based folders |
| `StudyNotes` folder | Explicitly excluded |
| Languages | Vietnamese and English |
| Technical terminology | English terms may remain where appropriate |
| Page templates | Concept, Comparison, Algorithm / Implementation, Glossary |
| Glossary | Table View and optional Detail View |
| Internal links | Link related topics where useful |
| Implementation | Wait until the specification is reviewed and approved |

---

## 11. Open questions to confirm

1. **Primary language:** Should Vietnamese be the canonical source, English be the canonical source, or can each topic start in either language?
2. **Missing translation:** What should happen when the equivalent page does not exist in the selected language?
3. **Subject structure:** Is the proposed subject list correct? In particular, should Embedded be under Programming or be a top-level subject?
4. **Folder/file naming:** Should folder and file names consistently use English, even when the article content is Vietnamese?
5. **Navigation maintenance:** Is manually maintaining the VitePress sidebar acceptable, or should navigation be generated from the Markdown folder structure?
6. **Incomplete notes:** Should incomplete notes be published with a visible `Draft` / `Needs review` label, or kept out of the website until completed?
7. **`StudyNow`:** Should it become a learning-roadmap page, or should its entries be distributed into their relevant subject folders?
8. **`Overview`:** Should it become the main knowledge index, or should the VitePress home page take over that role?
9. **`Sheet5` and temporary/empty sheets:** Which content should be retained, and which should be excluded?

---

## 12. Review boundary

This document records the current understanding and proposed design for review before implementation.

It does **not** mean that:
- The folder structure is final.
- Every workbook sheet has been fully classified.
- Every topic has been converted into Markdown.
- Vietnamese and English content has been translated.
- VitePress has been installed or configured.
- GitHub Pages has been deployed.

The next step is to review this specification, correct any misunderstandings, and confirm the open decisions. Implementation should begin only after that review.
