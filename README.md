<div align="center">

# 3DP AGENT

**a place to see, feel, and question a 3D print before it exists**

<br>

<img src="test.gif" alt="3DP Agent" width="780">

<br><br>

[![live demo](https://img.shields.io/badge/live-demo-00C7B7?style=flat-square&logo=vercel&logoColor=white)](https://3dp-agent.vercel.app)
[![license](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/BougieZoe/3DP-Agent-/blob/main/LICENSE)
[![stars](https://img.shields.io/github/stars/BougieZoe/3DP-Agent-?style=flat-square&color=yellow)](https://github.com/BougieZoe/3DP-Agent-/stargazers)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![Three.js](https://img.shields.io/badge/Three.js-r184-000000?style=flat-square&logo=threedotjs)](https://threejs.org)

<br>

**[→ 3dp-agent.vercel.app](https://3dp-agent.vercel.app)**

</div>

<br>

---

<br>

Upload an STL. See it move. Ask it questions.

No account. No cloud. No waiting.  
Everything runs in your browser.

<br>

---

<br>

## what it does

<br>

**free — no key needed**

| | |
|:--|:--|
| wall thickness | catches regions too thin to survive printing |
| overhang | flags faces beyond 45° — support territory |
| volume & mass | material usage, weight estimate |
| dimensions | exact XYZ in mm |
| watertight | open mesh detection |
| quick report | settings, material, time — instant |

<br>

**AI chat — your key, your choice**

Point it at Claude, OpenAI, or Gemini.  
Ask what you actually want to know:

> *"Where will this warp?"*  
> *"Is PETG the right call here?"*  
> *"How do I get rid of most of the support?"*

The AI sees the real geometry — not just the filename.  
Your key stays in your browser. Nothing leaves your machine.

<br>

---

<br>

## how it works

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#a3c4f3', 'primaryBorderColor': '#2c5aa6', 'lineColor': '#5a8ddf'}}}%%
flowchart LR
    User[User] -->|drag STL| Browser[Browser App]
    Browser --> STL[STL Loader]
    Browser --> Rules[Rule Engine]
    Rules -->|fast path| Result[Local Analysis<br/>thickness · overhang · volume]
    Rules -->|needs AI| AI[AI API]
    AI --> Models[Claude · OpenAI · Gemini]
    Result --> Report[Quick Report]
    Models --> Chat[AI Chat Answer]
```

<br>

---

<br>

## stack

```
React 19 · TypeScript · Three.js · React Three Fiber · Tailwind v4 · Vite 7
```

<br>

---

<br>

## run it

```bash
git clone https://github.com/BougieZoe/3DP-Agent-
cd 3DP-Agent-
pnpm install
pnpm dev
```

Add your AI key inside the app. Everything else works out of the box.

<br>

---

<br>

## who it's for

Designers catching issues before handoff.  
Engineers who want a second opinion fast.  
Manufacturers reviewing files before they quote.  
Anyone who's had a print fail and didn't know why.

<br>

---

<br>

## roadmap

- [ ] PDF export
- [ ] slicer settings output
- [ ] batch analysis
- [ ] cost estimation by material

<br>

---

<br>

## license

MIT.  
If this saves you a failed print, a ⭐ is appreciated.

<br>

---

<div align="center">
<sub>EN · 日本語 · 中文 · <a href="https://github.com/BougieZoe">@BougieZoe</a></sub>
</div>
