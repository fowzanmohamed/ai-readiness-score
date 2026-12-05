<p align="center">
  <img src="assets/banner.png" alt="AI Readiness Score: are your semantic models ready for Fabric IQ?" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-F2%2B-0078D4?style=flat-square" alt="Microsoft Fabric F2+">
  <img src="https://img.shields.io/badge/Fabric%20IQ-ontology%20%26%20data%20agents-7C3AED?style=flat-square" alt="Fabric IQ">
  <img src="https://img.shields.io/badge/Power%20BI-Direct%20Lake-F2C811?style=flat-square" alt="Power BI Direct Lake">
  <img src="https://img.shields.io/badge/install-1%20notebook-2FBE91?style=flat-square" alt="1 notebook">
  <img src="https://img.shields.io/badge/license-MIT-6B7280?style=flat-square" alt="MIT licence">
</p>

<p align="center">
  <b>Find out whether your Power BI semantic models are ready to become one Fabric IQ ontology, before you build it.</b><br>
  Import one notebook into Microsoft Fabric, name the models you plan to combine, click <b>Run all</b>.
</p>

<p align="center">
  <a href="media/AI_Readiness_Demo.mp4"><img src="assets/demo.gif" alt="Name your groups, read the score, fix the biggest wins first" width="85%"></a>
</p>

**▶ Watch the full demo (1:14)** ([media/AI_Readiness_Demo.mp4](media/AI_Readiness_Demo.mp4)): import the notebook, name your groups, Run all, read the report.

---

## Why this exists

A Fabric IQ ontology is built from your semantic models, and a data agent answers questions from that ontology.
Problems that are harmless inside one model show up when several models become one ontology:

- `Net Revenue` means one formula in Sales and a different one in Customer Service. The ontology keeps one, and the agent gives a confident, wrong number.
- `Customer` in one model is `dim_cust` in another, so the ontology builds two customer entities.
- HR keys employees as `E1001`, Payroll as `1001`. Nothing joins, and cross-model questions come back empty.

None of this shows up in a single report. The AI Readiness Score finds it before you build the ontology.

## ✨ What you get

| | |
|---|---|
| 🎯 **A readiness score per model and per group** | 0–100 and A–F, with a verdict: *Ready for Fabric IQ*, *Fix first* or *Not ready* |
| ⚔️ **Same name, different logic** | Every measure that exists in several models with different DAX, side by side |
| 🔗 **Business concepts across models** | Which tables are the same concept, whether they're named the same, and whether their keys actually match, value by value |
| 🛠️ **What to fix, in order** | Every finding ranked by the points it gives back, with the exact object and how to fix it |
| 📉 **Where the points went** | How the score drops from 100 across descriptions, naming, structure and cross-model consistency |
| 🔄 **Re-run any time** | Fix the models, run it again, and see the score climb |

## Quick start (about 5 minutes)

> **You need:** a workspace on Fabric capacity (F2 or higher, or a Trial) and access to the semantic models you want to check.

1. **Download** [`NB_AIReadiness.ipynb`](../../releases/latest/download/NB_AIReadiness.ipynb) from the [latest release](../../releases/latest).
2. In your workspace: **Import → Notebook → From this computer**.
3. In the **CONFIG** cell, list the models you plan to put into the same ontology:

   ```python
   ONTOLOGY_GROUPS = {
       "Commerce": ["Sales Model", "Supply Chain Model", "Customer Service Model"],
       "People":   ["HR Model", "Payroll Model"],
   }
   ```

4. Click **Run all**, then open the **AI Readiness** report in the same workspace.

The notebook creates the lakehouse, scores the models, and builds the semantic model and the report itself. Nothing to upload, no Power BI Desktop.

## 🧩 Groups: you decide which models belong together

Grouping isn't automatic, because only you know which models you plan to put into the same ontology.

- **One group = one planned ontology.** Cross-model checks (same measure with different logic, the same concept under different names, keys that don't match) run **inside each group only**. A Sales `Date` and an HR `Date` are only compared if you put Sales and HR in the same group.
- **Group score = the average of its models.** The **Ontology group** filter on the dashboard switches between groups.
- **Leave it as `{}`** and every semantic model in the workspace is scored as one group called *All models*. Good for a first look; set real groups once you know your plan.
- Models you don't list are skipped. Names must match the semantic model names exactly, and a model can only be in one group.

## 🧮 How the score works

| Category | Weight | What it checks |
|---|---|---|
| Descriptions | 25% | Share of visible tables, columns and measures that have a description |
| Naming | 20% | Share of names an agent can read: no `tbl_`/`dim_` prefixes, no `Measure 2`, no abbreviations or snake_case, no `_v2`/`_final` on the model |
| Structure | 20% | A marked date table, active single-direction relationships, hidden foreign keys, format strings on measures |
| Cross-model consistency | 35% | Starts at 100 and loses points for each problem inside the group: same measure name with different logic (20), keys that share no values (20), concept named differently (10), key named differently or a different data type (10), key spelled differently or keys that only partly overlap (5) |

**Grades:** A ≥ 90 · B ≥ 80 · C ≥ 70 · D ≥ 60 · F < 60.
**Verdict:** 80+ *Ready for Fabric IQ*, 60–79 *Fix before building an ontology*, below 60 *Not ready*.

## ⚙️ How it works

```mermaid
flowchart LR
    A[Semantic models<br/>you list in groups] -->|reads metadata and key values| B(NB_AIReadiness<br/>Python notebook)
    K[Built-in kit<br/>model + report definition] -->|first run and upgrades| B
    B -->|writes results| L[(LH_AIReadiness<br/>Delta tables)]
    L -->|Direct Lake| M[AI Readiness<br/>semantic model]
    M --> R[AI Readiness<br/>report]
```

- **Reads, never writes:** it reads model metadata through [Semantic Link](https://learn.microsoft.com/fabric/data-science/semantic-link-overview) and runs small DAX queries to compare the distinct key values of shared concepts. It never changes your models.
- **Direct Lake:** the report reads the lakehouse directly, so there is no refresh to schedule and no credentials to store.
- **Builds and upgrades the report itself:** the model and report definitions are stored inside the notebook and created through the Fabric API. When a newer notebook carries a newer dashboard, the next run upgrades it.
- **Capacity friendly:** a plain Python session (2 vCores), no Spark. Key comparison can be switched off (`CHECK_KEY_VALUES = False`) or capped (`MAX_KEY_VALUES`).

## 📸 Screenshots

![The Readiness Overview page](screenshots/01_overview.png)

| Model scorecard and Fabric IQ verdict | KPI insight on hover |
|---|---|
| ![](screenshots/02_scorecard_verdict.png) | ![](screenshots/03_kpi_hover.png) |
| **What to fix, ranked** | **Same name, different logic · Concepts across models** |
| ![](screenshots/04_what_to_fix.png) | ![](screenshots/05_conflicts_concepts.png) |

<p align="center">
  <img src="screenshots/06_affected_objects.png" alt="Affected objects with how to fix" width="90%">
</p>

## 🗺️ Roadmap

- [ ] **Before and after:** keep every run so you can see a group move from *Not ready* to *Ready*
- [ ] **Suggested mapping:** propose the one name and key for each shared concept
- [ ] **Ontology export:** hand the agreed entity names and keys to Fabric IQ

Ideas and feedback are welcome in [Issues](../../issues).

## 🙌 Related

- [Semantic Model Health](https://github.com/fowzanmohamed/semantic-model-health): best-practice health score for every semantic model.
- Built on Microsoft's [Semantic Link](https://learn.microsoft.com/fabric/data-science/semantic-link-overview) and [Semantic Link Labs](https://github.com/microsoft/semantic-link-labs).

---

<p align="center">
  Created by <b>Mohamed Fowzan</b> · Power BI &amp; Microsoft Fabric · Fabric Community Super User<br>
  <sub>Released under the <a href="LICENSE">MIT licence</a>.</sub>
</p>
