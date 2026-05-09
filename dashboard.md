---
type: dashboard
created: 2026-05-09
cssclasses: [dashboard]
---
# AI Wiki Dashboard
 
`$= "Last updated: " + dv.pages('"wiki"').sort(p => p.last_updated, "desc").first()?.last_updated?.toFormat("yyyy-MM-dd")` · [[index|Full Index]] · [[log|Change Log]]

---

> [!stats]
>
> > [!stat] 🧠 Concepts
> > `$= dv.pages('"wiki/concepts"').length`
>
> > [!stat] 🗺️ Topics
> > `$= dv.pages('"wiki/topics"').length`
>
> > [!stat] 🏷️ Entities
> > `$= dv.pages('"wiki/entities"').length`
>
> > [!stat] 📄 Sources
> > `$= dv.pages('"wiki/sources"').length`
>
> > [!stat-accent] Total Pages
> > `$= dv.pages('"wiki"').length`

> [!navrow]
>
> > [!nav] Topics
> > - [[wiki/topics/ai-agents|🤖 AI Agents]]
> > - [[wiki/topics/ai-software-engineering|💻 AI Software Engineering]]
> > - [[wiki/topics/ai-security|🔒 AI Security]]
> > - [[wiki/topics/ai-governance|⚖️ AI Governance]]
> > - [[wiki/topics/agentic-commerce|🛒 Agentic Commerce]]
> > - [[wiki/topics/retrieval-augmented-generation|🔍 RAG]]
>
> > [!nav] Key Concepts
> > - [[wiki/concepts/agent-harness|Agent Harness]]
> > - [[wiki/concepts/cognitive-biases|Cognitive Biases]]
> > - [[wiki/concepts/ai-adoption|AI Adoption]]
> > - [[wiki/concepts/vibe-coding|Vibe Coding]]
> > - [[wiki/concepts/context-engineering|Context Engineering]]

```dataviewjs
const pages = dv.pages('"wiki/topics"').sort(p => p.source_count, "desc").array();
const max = pages[0]?.source_count ?? 1;
const min = pages[pages.length - 1]?.source_count ?? 1;
const range = max - min || 1;

dv.container.classList.add("bento-data-card");
dv.el("span", "🗺️ Topics by Coverage", {cls: "bento-card-title"});

const cloud = dv.container.createEl("div", {cls: "concept-cloud"});
for (const p of pages) {
  const t = (p.source_count - min) / range;
  const a = cloud.createEl("a", {text: p.name ?? p.file.name.replace(/-/g, " "), cls: "concept-tag"});
  a.style.fontSize = (0.72 + t * 1.6) + "em";
  a.style.opacity = (0.45 + t * 0.55).toFixed(2);
  a.setAttribute("data-href", p.file.path);
  a.href = "#";
  a.addEventListener("click", e => { e.preventDefault(); app.workspace.openLinkText(p.file.path, "", false); });
}
```

```dataviewjs
const pages = dv.pages('"wiki/entities"').sort(p => p.source_count, "desc").limit(40).array();
const max = pages[0]?.source_count ?? 1;
const min = pages[pages.length - 1]?.source_count ?? 1;
const range = max - min || 1;

dv.container.classList.add("bento-data-card");
dv.el("span", "🏷️ Entities", {cls: "bento-card-title"});

const cloud = dv.container.createEl("div", {cls: "concept-cloud"});
for (const p of pages) {
  const t = (p.source_count - min) / range;
  const a = cloud.createEl("a", {text: p.name ?? p.file.name.replace(/-/g, " "), cls: "concept-tag"});
  a.style.fontSize = (0.72 + t * 1.6) + "em";
  a.style.opacity = (0.45 + t * 0.55).toFixed(2);
  a.setAttribute("data-href", p.file.path);
  a.href = "#";
  a.addEventListener("click", e => { e.preventDefault(); app.workspace.openLinkText(p.file.path, "", false); });
}
```

```dataviewjs
dv.container.classList.add("bento-data-card");
dv.el("span", "🕐 Recently Updated", {cls: "bento-card-title"});
dv.table(["Page", "Type", "Updated"],
  dv.pages('"wiki"')
    .where(p => p.last_updated)
    .sort(p => p.last_updated, "desc")
    .limit(15)
    .map(p => [p.file.link, p.type, p.last_updated])
);
```

```dataviewjs
const pages = dv.pages('"wiki/concepts"').sort(p => p.source_count, "desc").limit(40).array();
const max = pages[0]?.source_count ?? 1;
const min = pages[pages.length - 1]?.source_count ?? 1;
const range = max - min || 1;

dv.container.classList.add("bento-data-card");
dv.el("span", "🧠 Top Concepts by Coverage", {cls: "bento-card-title"});

const cloud = dv.container.createEl("div", {cls: "concept-cloud"});
for (const p of pages) {
  const t = (p.source_count - min) / range;
  const a = cloud.createEl("a", {text: p.file.name.replace(/-/g, " "), cls: "concept-tag"});
  a.style.fontSize = (0.72 + t * 1.6) + "em";
  a.style.opacity = (0.45 + t * 0.55).toFixed(2);
  a.setAttribute("data-href", p.file.path);
  a.href = "#";
  a.addEventListener("click", e => { e.preventDefault(); app.workspace.openLinkText(p.file.path, "", false); });
}
```

```dataviewjs
dv.container.classList.add("bento-data-card");
dv.el("span", "📄 Recent Sources", {cls: "bento-card-title"});
dv.table(["Page", "Type", "Date"],
  dv.pages('"wiki/sources"')
    .sort(p => p.date, "desc")
    .limit(20)
    .map(p => [p.file.link, p.source_type, p.date])
);
```
