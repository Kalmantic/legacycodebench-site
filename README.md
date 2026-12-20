# LegacyCodeBench Website

Official website for [LegacyCodeBench](https://github.com/Kalmantic/legacycodebench) — a benchmark for evaluating how well AI systems understand and document legacy COBOL code.

## About

LegacyCodeBench tests whether AI-generated documentation is accurate enough to regenerate working code — not just whether it looks plausible. The benchmark includes 200 tasks across 4 difficulty tiers, with execution-based testing and ground-truth scoring.

## Scoring Methodology

**LCB Score = (0.30 × SC) + (0.20 × DQ) + (0.50 × BF)**

| Component | Weight | Description |
|-----------|--------|-------------|
| **SC** (Structural Completeness) | 30% | Element coverage vs auto-extracted ground truth from source code |
| **DQ** (Documentation Quality) | 20% | Algorithmic assessment of structure and readability |
| **BF** (Behavioral Fidelity) | 50% | Claims verified via execution — does the doc accurately describe behavior? |

## Task Complexity Tiers

| Tier | Name | LOC Range | Characteristics |
|------|------|-----------|-----------------|
| T1 | Basic | 300-500 | Simple, linear programs with minimal branching |
| T2 | Moderate | 500-1000 | PERFORM loops, file I/O operations |
| T3 | Complex | 1000-2000 | External calls, complex business rules |
| T4 | Enterprise | 2000+ | GO TO spaghetti, CICS/DB2 integration |

## Local Development

This is a static HTML site. To run locally:

```bash
# Clone the repository
git clone https://github.com/Kalmantic/legacycodebench-site.git
cd legacycodebench-site

# Serve locally
python -m http.server 8080
```

Then open http://localhost:8080 in your browser.

## Project Structure

```
legacycodebench-site/
├── index.html          # Homepage with leaderboard
├── leaderboard.html    # Detailed leaderboard view
├── scoring.html        # Scoring methodology
├── datasets.html       # Available datasets
├── docs.html           # Documentation
├── assets/
│   ├── styles.css      # Stylesheet
│   └── leaderboard.js  # Leaderboard rendering
└── results/
    └── leaderboard.json  # Benchmark results data
```

## Submitting Results

1. Run the benchmark using the [CLI tool](https://github.com/Kalmantic/legacycodebench)
2. Generate JSON results with `legacycodebench evaluate`
3. Open a pull request adding your results to this repository
4. Maintainers will review and update the leaderboard

## Related Links

- [LegacyCodeBench CLI](https://github.com/Kalmantic/legacycodebench) — The benchmark evaluation tool
- [Live Site](https://kalmantic.github.io/legacycodebench-site/) — View the leaderboard online

## License

MIT License — see [LICENSE](LICENSE) for details.

## Contact

For questions or feedback, contact [nikita@kalmantic.com](mailto:nikita@kalmantic.com).

---

Built by [Kalmantic](https://www.kalmantic.com): Kalmantic is an applied AI lab that studies the work AI can do, builds tools that do it reliably, and publishes open research; teams use our tools or engage us to solve their applied AI problems.
