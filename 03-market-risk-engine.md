# Market Risk Engine

Your task is to build a market risk engine that calculates Value-at-Risk (VaR) and Expected Shortfall (ES) for a portfolio of JSE-listed shares, backtests the results, runs as a scheduled daily job, and shows the results on a dashboard. The engine is a .NET service with an API. The dashboard consumes that API and must not touch the engine's storage directly.

The purpose of this project is to show that you can build what a bank's risk technology team builds: a correct, testable calculation engine, a reliable batch process, and clear reporting. It should combine sound risk methodology with good engineering.

The project is scoped to be completed alongside normal work commitments. We are not looking for a full regulatory capital system. We are looking for correct risk measures, clean architecture and an honest backtest.

## Key Features

### 1. Market Data

- Load daily closing prices for a portfolio of 10 to 20 JSE shares. Yahoo Finance tickers use the `.JO` suffix (for example `NPN.JO`). Document the source and download date.
- Store prices locally (SQLite or PostgreSQL).
- Handle missing prices, trading holidays and corporate actions. Use adjusted closes, and document how gaps are filled or excluded.
- Market data loading must be behind an interface, so the source can be replaced without changing the calculations.

### 2. Portfolio and Positions

- Define a portfolio as positions (instrument and quantity), seeded from a configuration file.
- Value the portfolio in rand on each date.
- Positions may be static for this project. Document that assumption.

### 3. Returns

- Calculate daily log returns per instrument.
- Calculate portfolio profit and loss for each scenario by revaluing the positions. Do not just weight the returns, so the approach extends to non-linear instruments later.

### 4. Value-at-Risk

Implement three methods, each behind the same interface:

| Method | Approach |
|---|---|
| Historical simulation | Apply the last N days of actual returns (e.g. N = 250 or 500) to today's portfolio and take the loss at the chosen percentile. |
| Parametric (variance-covariance) | Assume normal returns: VaR = z × σ_portfolio × portfolio value, using the covariance matrix of returns. |
| Monte Carlo | Simulate correlated returns using the Cholesky decomposition of the covariance matrix, revalue, and take the percentile. |

- Default to a 1-day horizon at 99% confidence. Both must be configurable.
- Support multi-day horizons using √T scaling, and document its limitations.
- Report VaR as a positive rand loss amount.

### 5. Expected Shortfall

- Calculate ES as the average loss beyond the VaR level, for each method where it applies.
- Support 97.5% confidence. This is the Basel FRTB standard; explain in the README why it is used.

### 6. Backtesting

- Compare each day's 99% 1-day VaR with the next day's actual P&L, and count the exceptions (days the loss was bigger than the VaR).
- Apply the Kupiec proportion-of-failures test and report the likelihood ratio and whether the model passes at the 95% level.
- Apply the Basel traffic-light zones over 250 days at 99%: green for 0–4 exceptions, yellow for 5–9, red for 10 or more.

### 7. Scheduled Daily Run

- The daily run loads the latest prices, recalculates every measure, stores the results with a run ID and timestamp, and logs a summary.
- Run it locally with a hosted background service or a command-line job. Running it on AWS (EventBridge schedule triggering Lambda or ECS) is a bonus.
- A failed run must be visible: it is logged, recorded with a failed status, and never silently skipped.
- Re-running the same date must replace that date's results, not duplicate them.

### 8. Risk API

Expose a .NET API that returns, at a minimum:

- The latest VaR and ES by method
- VaR history over a date range
- Backtest results and the current traffic-light zone
- Contribution to VaR by position (component VaR, or incremental VaR as a simpler option)
- The status of the latest runs

### 9. Dashboard

Build a dashboard in Angular or Blazor that shows:

- Current VaR and ES for each method, side by side
- A chart of VaR history against actual P&L, with exceptions highlighted
- The backtest summary and traffic-light zone
- Contribution to risk by position
- Clear loading, empty and error states

### 10. Input Validation

At a minimum:

- Confidence levels are between 0 and 1 (exclusive).
- Horizons and lookback windows are positive and within configured limits.
- Date ranges are valid, with the start before the end.
- The calculation refuses to run when there isn't enough price history for the lookback window, and gives a clear message.

## Scope Assumptions

- Authentication and authorisation are not required.
- Equities only, in ZAR. FX, rates and derivatives are optional extensions.
- Positions are static.
- Realtime updates are not required. Daily is enough.
- Stressed VaR and FRTB capital are not required.

## Review Criteria

### GitHub Submission

- Engine, API, tests and dashboard live in one repository.
- `.gitignore` is present. Downloaded market data is not committed, unless it's a small sample used by the tests.
- Commits follow the Git standards at the end of this file.
- `main` builds and runs.
- Bonus: tags per milestone and automated builds.

### Documentation

- The README explains each VaR method, its assumptions and when it fails (for example, parametric VaR understates fat-tailed losses).
- The backtest results are discussed honestly, including any red or yellow zones.
- Public APIs and calculation classes have XML documentation comments.

### Solution Structure

    market-risk-engine/
    ├── src/
    │   ├── MarketRisk.Domain/          positions, returns, VaR/ES calculators, backtests
    │   ├── MarketRisk.Application/     daily run orchestration, use cases
    │   ├── MarketRisk.Infrastructure/  market data loaders, persistence
    │   ├── MarketRisk.Api/             HTTP endpoints, OpenAPI
    │   └── MarketRisk.Worker/          scheduled daily run
    ├── tests/                          unit and integration tests
    ├── web/                            Angular or Blazor dashboard
    └── docs/                           methodology and backtest notes

The calculations must not depend on the database, the HTTP layer or the scheduler.

### SOLID and Design

- An `IVaRCalculator`-style interface with one implementation per method. A new method (for example filtered historical simulation) can be added without changing the others.
- A separate interface for market data, so a file, database or API source can be swapped in.
- Calculation inputs and outputs are immutable.

### Unit Tests

At a minimum, test:

- Log returns on a small hand-calculated price series
- Historical VaR and ES on a known P&L vector, where the answer can be read off by hand
- Parametric VaR against a hand-calculated two-asset example
- That Monte Carlo VaR converges to parametric VaR for normal returns (seeded and within tolerance)
- The Cholesky decomposition (L × Lᵀ reproduces the covariance matrix)
- The Kupiec test statistic for a known exception count
- The traffic-light zone boundaries (4, 5, 9 and 10 exceptions)
- Insufficient-history and invalid-input errors
- That re-running a date replaces its results

### Error Handling

- The API returns RFC 9457 `ProblemDetails` with clear messages.
- The daily job logs structured errors and records failed runs.
- The dashboard shows a clear message when data is missing or stale, for example "Last successful run: 3 days ago".

## Technical Expectations

- .NET 10 for the engine, API and worker
- Angular or Blazor dashboard
- SQLite or PostgreSQL persistence
- OpenAPI/Swagger documentation
- xUnit tests, with frontend tests for the main components
- GitHub Actions CI
- A README with setup and run steps

## Optional Enhancements

- AWS deployment: EventBridge schedule, Lambda or ECS, and S3 for market data
- Docker Compose for the API, worker, database and dashboard
- Stressed VaR using a historical crisis window (for example 2008 or March 2020)
- Filtered historical simulation (volatility-scaled with EWMA or GARCH)
- Christoffersen's independence test alongside Kupiec
- Options in the portfolio, revalued with the Option Pricing Library
- Benchmarks of Monte Carlo VaR with and without parallel processing

## README Must Cover

- Solution structure and how the pieces connect
- How to load market data
- How to run the API, the worker and the dashboard
- How to run the tests
- Methodology, assumptions and limitations
- Backtest results and what they mean

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/solution-setup`: solution, CI, README skeleton
2. `feat/market-data-loader`: price loading and storage
3. `feat/portfolio-returns`: positions, valuation, log returns
4. `feat/historical-var-es`: historical simulation VaR and ES
5. `feat/parametric-var`: covariance matrix and parametric VaR
6. `feat/monte-carlo-var`: Cholesky and simulated VaR
7. `feat/backtesting`: exceptions, Kupiec, traffic light
8. `feat/daily-run-worker`: scheduled run and run history
9. `feat/risk-api`: endpoints and OpenAPI
10. `feat/web-dashboard`: dashboard
11. `chore/readme-docs`: methodology and results write-up

## Summary

A successful project produces risk numbers you can trust and explain, from a process that runs reliably every day. Correct maths, honest backtesting and clean separation between calculation, scheduling and presentation matter more than the number of features.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `feat/historical-var-es`, `fix/missing-price-gaps`, `chore/readme-ci`.
- Dashboard work is prefixed `web-` (`feat/web-var-history-chart`). Engine, API and worker work has no prefix (`feat/backtesting`).
- Check `git branch --show-current` and `git status` before starting work.
- One feature or fix per branch, merged by pull request into `development`.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `chore`, `test`, `docs`, `perf`.
- **Scope** is optional. The only scope in use is `web`, for dashboard-only changes: `fix(web): show a stale-data warning after a failed run`. Leave it off for backend or full-stack changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `feat: backtest daily VaR with Kupiec and traffic-light zones`
  - Good: `perf: simulate Monte Carlo VaR paths in parallel`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** usually omitted. Add one when a methodology change alters reported numbers, and say by how much.
- `perf:` commits include before and after timings in the body.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, and the pass count.
  - **Risk number impact:** any change to VaR, ES or backtest results, with before and after figures.
  - **How to verify:** runnable steps, including screen widths to check for dashboard work.
  - **Notes:** caveats, what wasn't tested, and decisions the reviewer should know about.
- Be honest in Notes. Say what was not tested, for example behaviour across a JSE trading holiday.

## Tags

- Tag each milestone with semantic versioning on `main`: `v0.1.0` (historical VaR), `v0.2.0` (all three methods and backtesting), `v1.0.0` (worker, API and dashboard).

## History hygiene

- Don't commit secrets, `.env` files, AWS credentials, downloaded market data or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always build and run. CI (`.github/workflows/ci.yml`) builds and tests the whole solution on every push and PR.
