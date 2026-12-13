# The Two-Sided Secretary Problem: Why the 37% Rule Becomes the 1% Rule When the Person You Are Dating Is Also Using It

**Jimmy Edgar** · @jimmyedgar · Working paper, 2026

📄 **[Read the paper (PDF)](secretary.pdf)**

> someone wrote a research paper proving the 37% dating rule becomes the 1% rule when the person you're dating is also using it 😭😭😭😭😭

## Abstract

The secretary problem tells you to reject the first $37%$ of your dates and then commit to the first one who beats them all; this finds the best of $n$ with probability $1/e$. The dates are assumed not to have read the same blog post. We let both sides run the rule and require mutual acceptance. Every probability in the classical solution is then divided by $r+1$, where $r$ is the number of people you reject. With $100$ dates, the chance of ending up with your best falls from $37%$ to $0.98%$, the chance of ending up with anyone falls from $63%$ to $1.66%$, and $98.3%$ of the market is back on the apps. More dates make it worse. Every cutoff above a small threshold is an equilibrium, so everyone waiting too long is self-enforcing: you cannot lower your standards unilaterally, because the other side's standards bind first. With 100 dates, the optimal number of people to reject when everyone cooperates is two.

## Build

The paper is a single LaTeX file. Compile it with [Tectonic](https://tectonic-typesetting.github.io):

```bash
tectonic secretary.tex
```

This is satire. The math is real.
