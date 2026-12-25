# Graph Report - nandhakumar-portfolio  (2026-12-25)

## Corpus Check
- 20 files · ~2,637 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 4 file(s) not represented in the graph (top: .css 2, (none) 1, .ico 1)

## Summary
- 102 nodes · 141 edges · 16 communities (10 shown, 6 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `c2c820e4`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- App.js
- Learn More
- package.json
- manifest.json
- index.js
- scripts
- How to Add Your Resume
- dependencies
- extends
- browserslist
- @testing-library/jest-dom
- @testing-library/react
- @testing-library/dom@^10.4.1
- @testing-library/user-event@^13.5.0

## God Nodes (most connected - your core abstractions)
1. `react` - 15 edges
2. `App()` - 12 edges
3. `scripts` - 7 edges
4. `Learn More` - 7 edges
5. `Available Scripts` - 5 edges
6. `How to Add Your Resume` - 5 edges
7. `@testing-library/jest-dom` - 3 edges
8. `@testing-library/react` - 3 edges
9. `react-dom` - 3 edges
10. `web-vitals` - 3 edges

## Surprising Connections (you probably didn't know these)
- `App()` --calls--> `Awards()`  [EXTRACTED]
  src/App.js → src/Awards.js
- `App()` --calls--> `Certificates()`  [EXTRACTED]
  src/App.js → src/Certificates.js
- `App()` --calls--> `Education()`  [EXTRACTED]
  src/App.js → src/Education.js
- `App()` --calls--> `Experience()`  [EXTRACTED]
  src/App.js → src/Experience.js
- `App()` --calls--> `Home()`  [EXTRACTED]
  src/App.js → src/Home.js

## Import Cycles
- None detected.

## Communities (16 total, 6 thin omitted)

### Community 0 - "App.js"
Cohesion: 0.18
Nodes (13): react, App(), Awards(), certificates, Certificates(), Education(), Experience(), Home() (+5 more)

### Community 1 - "Learn More"
Cohesion: 0.14
Nodes (13): Advanced Configuration, Analyzing the Bundle Size, Available Scripts, Code Splitting, Deployment, Getting Started with Create React App, Learn More, Making a Progressive Web App (+5 more)

### Community 2 - "package.json"
Cohesion: 0.29
Nodes (7): devDependencies, gh-pages@^6.3.0, homepage, name, private, version, gh-pages

### Community 3 - "manifest.json"
Cohesion: 0.25
Nodes (7): background_color, display, icons, name, short_name, start_url, theme_color

### Community 4 - "index.js"
Cohesion: 0.33
Nodes (4): web-vitals@^2.1.4, web-vitals, root, reportWebVitals()

### Community 5 - "scripts"
Cohesion: 0.29
Nodes (7): scripts, build, deploy, eject, predeploy, start, test

### Community 6 - "How to Add Your Resume"
Cohesion: 0.29
Nodes (6): Building for Production:, How to Add Your Resume, Resume Setup Instructions, Steps:, Testing:, What's New in Your Portfolio:

### Community 7 - "dependencies"
Cohesion: 0.33
Nodes (6): dependencies, react@^19.2.4, react-dom@^19.2.4, react-scripts@5.0.1, react-dom, react-scripts

### Community 8 - "extends"
Cohesion: 0.50
Nodes (4): eslintConfig, extends, react-app, react-app/jest

### Community 9 - "browserslist"
Cohesion: 0.67
Nodes (3): browserslist, development, production

## Knowledge Gaps
- **2 isolated node(s):** `react-app`, `react-app/jest`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 45 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `App.js` to `package.json`, `index.js`, `dependencies`, `About.js`, `Contact.js`?**
  _High betweenness centrality (0.243) - this node is a cross-community bridge._
- **What connects `react-app`, `react-app/jest` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Learn More` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Why does `scripts` connect `scripts` to `package.json`?**
  _High betweenness centrality (0.081) - this node is a cross-community bridge._
- **Why does `dependencies` connect `dependencies` to `package.json`, `index.js`, `@testing-library/jest-dom`, `@testing-library/react`, `@testing-library/dom@^10.4.1`, `@testing-library/user-event@^13.5.0`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._