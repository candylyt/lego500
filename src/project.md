---
title: Project Sketches
---

```js
import { FileAttachment } from "observablehq:stdlib";

// const sp500 = FileAttachment("./assets/s&p500.png");

const sp500_summary =
  "The S&P 500 (Standard & Poor's 500) is a stock market index tracking the performance of 500 leading, large-cap U.S. publicly traded companies. It is considered a premier gauge of large-cap U.S. equities and covers approximately 80% of available market capitalization, serving as a primary benchmark for the overall health of the U.S. economy.".split(
    " ",
  );
```

<details>
  <summary>S&P500</summary>
  A treemap that illustrates the the S&P500, where the size of the boxes corresponds to the market valuation of the company.
  <img src="./assets/s&p500.png">
</details>

<div class="grid grid-cols-3">
  <div class="card"><h1 class="red">A</h1></div>
  <div class="card"><h1 class="green">B</h1></div>
  <div class="card"><h1 class="blue">C</h1></div>
  <div class="card grid-colspan-3"><h1 class="yellow">D</h1></div>
  <div class="card"><h1 class="red">E</h1></div>
  <div class="card"><h1 class="green">F</h1></div>
  <div class="card"><h1 class="blue">G</h1></div>
</div>

<div style="margin-top: 100px;">
    <h1>Get to know more about S&P 500</h1>
</div>

```js
const summary_slider = view(
  Inputs.range([0, sp500_summary.length], { step: 1 }),
);
```

```js
const displayed_text = sp500_summary.slice(0, summary_slider).join(" ");
```

```js
display(
  html`<div
    style="
  max-width: 100%;
  word-wrap: break-word;
  overflow-wrap: break-word;
  white-space: normal;
"
  >
    ${displayed_text}
  </div>`,
);
```

```js
const gapminder = await FileAttachment("./data/gapminder.zip").zip();
display(gapminder.filenames);
```

```js
const continents = await gapminder.file("gapminder/continents.csv").csv();
display(Inputs.table(continents));
```

```js
display(continents.map((d) => d.Entity));
```
