# 953261 Lab 2 — Kad Café (Modern JavaScript)

| | |
|---|---|
| **Name** | _Keattisak Namnual_ |
| **Nickname** | _Ball_ |
| **Student ID** | _692115006_ |
| **Section** | 701 |

## How to run

```bash
cd lab02
npm run warmup   # Part B
npm test         # Part C
npm start        # Part D — the daily report
```

## My own function (Part D)

_Name of your function, what it returns, and which array methods it uses._

-export function itemsWithTag(menu, tag) 
-return menu
    .filter((item) => item.tags.includes(tag))
    .map((item) => item.name);
-filter and map 


## What I learned today

_Write 2–3 sentences in your own words: when would you use map, filter, find and reduce?_

know how to use (`map`, `filter`, `find`, `reduce`).
and know How to write and run unit tests using Node's built-in test runner (`npm test`).

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

I used Gemini to help explain JavaScript array methods, spread syntax and to troubleshoot test assertion errors during this lab.
