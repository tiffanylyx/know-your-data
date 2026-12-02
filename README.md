# Know Your Data

A prototype tool that helps middle school students understand a dataset in the space between *having a dataset* and *making a visualization*.

Part of Yixuan Li's research on epistemic data agency in decision-rich data visualization learning environments (Georgia Tech).

**Try it:** open `index.html` in a browser, or visit the GitHub Pages site for this repository.

## What it does

Six steps, each tied to a design principle:

1. **Rows**: What does one row stand for? Students read a row aloud as a real-world sentence.
2. **Columns**: What does each column mean? Students write a plain-words "data dictionary" right in the table header.
3. **Relationships**: Which columns tell rows apart, which columns add up to others, and how do rows relate inside a column?
4. **Domain & Purpose**: DPV Planning Worksheet questions 1–6 (topic, problem statement, audience, domain conventions, Big Idea type, story), plus checks for whether the table can answer the problem statement.
5. **Visual**: Worksheet questions 7–8 (chart type, position, color, shape, size, materials) and a chart sketch connected to the DPV. The tool analyzes variables against the DPV, but the student makes every choice.
6. **To Tableau**: Choose a table shape and copy a Tableau-ready CSV plus a decision trail.

Design principles: decisions stay with students; scaffold, don't simplify; data first, then chart; meaning over polish; keep exploration but tie it to meaning; make decisions visible.

## Notes

- The "thinking partner" is **simulated**: the questions come from fixed rules, not an AI model.
- The example datasets are made up, but shaped like real camp datasets.
- Everything runs in the browser. No data leaves the page, and nothing is saved after you close it.
