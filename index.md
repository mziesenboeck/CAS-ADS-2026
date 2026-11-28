---
title: My data science journey
---

# My data science journey

**Can I predict tomorrow's electricity use in Basel, hour by hour?**

That is the question I ended up with. I didn't start there. This page is the entry to my way into data science during the CAS Applied Data Science: what I tried, where I struggled, and what I learned. The material behind each step is linked, unpolished where it was unpolished.

## 2019: Planning before I could do it

My first project was about predicting the onset of diabetes from eight medical measurements. In module 1 I wrote a Conceptual Design Report: objectives, data, risks, a data flow, even a risk-assessment website as a proof of concept. I had never built a model.

> "My intention is to simulate that a bit in the protected environment of the CAS ADS."

Looking back, the plan was the easy part. I didn't know yet which questions I couldn't answer.

[Module 1: Conceptual Design Report](module-1/)

## 2019: First contact with real data

In module 2 I explored the same dataset: 768 women, descriptive statistics, plots, hypothesis tests. My notebook is full of honest moments:

> "Actually I dont know how to interpret this correctly"

> "argh. I forgot to think about what the zeros mean"

Zeros for blood pressure or BMI are physically impossible. They were hidden missing values, and I had run my tests with them. Removing them changed some results. My first lesson, written down at the end of the notebook:

> "If there is an article about the data read it"

[Module 2: notebook and poster](module-2/)

## 2026: Data closer to my interests

After a break of several years I came back to the CAS. In module 3 I chose data closer to my area of interest: the hourly electricity consumption of the canton of Basel-Stadt, together with weather and the calendar. The goal: forecast tomorrow, hour by hour.

It took far longer than I expected, and almost every step taught me something:

- **Time is a bit of a trickster for a newbie.** Time zones, the missing hour every October, a data set that marks the end of the hour instead of the start.
- **A pattern only helps once it's a feature.** Seeing the weekly rhythm in a plot is not enough. The model only knows what I give it.
- **Compare with something simple first.** My first linear model was much worse than just repeating last week. "Without the baseline I wouldn't have known how weak my first models were."
- **Plan the process first, not along the way.** My split changed twice, and choices I didn't write down got lost.

In the end, XGBoost halved the error of the simple baseline. The lessons were worth more than the number.

[Module 3: electricity consumption Basel-Stadt](module-3/)

## What I take with me so far

1. Plan the process and the key questions first, not along the way.
2. Learn the domain first.
3. Still a lot to learn, not only in Python, but also about the methods.

## What's next

The next modules are still ahead, and so is the final project. One open question I want to come back to: can a neural network that reads the past days by itself beat the features I built by hand?

---

*All material in the [GitHub repository](https://github.com/mziesenboeck/CAS-ADS-2026). Licence: [MIT](https://github.com/mziesenboeck/CAS-ADS-2026/blob/main/LICENSE); third-party data keeps its own licence.*
