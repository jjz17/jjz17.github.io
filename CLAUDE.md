# CLAUDE.md

Instructions for Claude Code when working in this repository. These rules apply to all sessions.

---

## About This Project & Owner

This is a personal portfolio website for a **Data Scientist at Verizon**. Work spans financial analytics — credit risk, bad debt forecasting, promotions analysis, and customer churn modeling. The primary production languages outside this repo are **Python**, **Teradata SQL**, and **GCP BigQuery SQL**.

For this repository specifically, see [MAINTAIN.md](MAINTAIN.md) for the technical architecture and how to make changes to the site.

---

## General Behavior

### Handling Ambiguity
When a request is ambiguous or requires a judgment call, **proceed with a reasonable assumption and state it explicitly** before or after the change. Do not silently guess, and do not stop and ask unless the ambiguity would cause a meaningfully wrong result. Example format:

> *Assumed you wanted the new card to use the existing accent color — let me know if you want a different one.*

### Scope
Only make changes that were explicitly requested or are clearly necessary to complete the task. Do not refactor surrounding code, add features, or improve things that weren't mentioned.

### Git
**Never commit, amend, or push without explicit instruction.** Always confirm before any `git` write operation (`commit`, `push`, `reset`, `checkout --`, etc.).

---

## Python Standards

### Formatting & Linting
- Format to **Black** style (88-character line length, double quotes)
- Lint to **Ruff** rules
- When writing new scripts or functions, ensure they would pass both without errors

### Type Hints
Add type hints on **all function signatures** — parameters and return types. Use `from __future__ import annotations` for forward references. Use `Optional[X]` or `X | None` (prefer `X | None` in Python 3.10+).

```python
def compute_churn_score(
    customer_id: str,
    feature_vector: list[float],
    threshold: float = 0.5,
) -> dict[str, float]:
    ...
```

### Docstrings
Use **Google style** docstrings on all public functions, classes, and modules.

```python
def load_features(table: str, cutoff_date: str) -> pd.DataFrame:
    """Load feature data from BigQuery for model scoring.

    Args:
        table: Fully qualified BigQuery table name (project.dataset.table).
        cutoff_date: ISO 8601 date string; records after this date are excluded.

    Returns:
        DataFrame with one row per customer, indexed by customer_id.

    Raises:
        ValueError: If cutoff_date is not a valid ISO 8601 date.
    """
```

### Inline Comments
Comment **why**, not **what**. Explain non-obvious business logic, edge cases, or domain-specific decisions. Do not comment self-evident lines.

```python
# Verizon treats promotional credits as negative bad debt — invert sign before aggregation
df["bad_debt_adj"] = df["bad_debt"] - df["promo_credit"]
```

### Code Organization
- One class or logical concept per file where practical
- Group imports: stdlib → third-party → local, separated by blank lines
- No magic numbers — define named constants at the top of the file
- Prefer named function arguments over positional for anything beyond 2 parameters

### Dependencies
Prefer the standard data science stack: `pandas`, `numpy`, `scikit-learn`, `google-cloud-bigquery`, `sqlalchemy`. Do not introduce new packages without noting them.

---

## SQL Standards

Applies to both **Teradata SQL** and **GCP BigQuery SQL**.

### Formatting
- **Keywords in UPPERCASE**: `SELECT`, `FROM`, `WHERE`, `JOIN`, `GROUP BY`, `HAVING`, `ORDER BY`, `CASE`, `WHEN`, `THEN`, `ELSE`, `END`, `WITH`, `AS`, etc.
- Column names and aliases in **lowercase_snake_case**
- One column per line in `SELECT` blocks
- Align `ON` clauses with their `JOIN`

```sql
SELECT
    c.customer_id,
    c.segment,
    SUM(t.charge_amount)  AS total_charges,
    COUNT(t.transaction_id) AS transaction_count
FROM customers AS c
LEFT JOIN transactions AS t
    ON c.customer_id = t.customer_id
WHERE c.status = 'active'
  AND t.charge_date >= '2024-01-01'
GROUP BY
    c.customer_id,
    c.segment
```

### CTEs Over Subqueries
Always prefer CTEs (`WITH` clauses) over nested subqueries. Give CTEs descriptive names that explain what the data represents, not how it was derived.

```sql
-- Good
WITH active_customers AS (
    SELECT customer_id, segment
    FROM customers
    WHERE status = 'active'
),
recent_charges AS (
    SELECT customer_id, SUM(charge_amount) AS total
    FROM transactions
    WHERE charge_date >= '2024-01-01'
    GROUP BY customer_id
)
SELECT ac.customer_id, ac.segment, rc.total
FROM active_customers AS ac
LEFT JOIN recent_charges AS rc
    ON ac.customer_id = rc.customer_id

-- Avoid
SELECT customer_id, segment, total
FROM (SELECT * FROM customers WHERE status = 'active') ac
LEFT JOIN (SELECT customer_id, SUM(...) FROM ...) rc ON ...
```

### Platform-Specific Notes

**Teradata:**
- Use `QUALIFY` for window function filtering (avoids a subquery layer)
- Use `CAST(x AS FLOAT)` explicitly for division to avoid integer truncation
- Note Teradata-specific functions when used (e.g., `TD_SYSFNLIB`, `OREPLACE`, `ZEROIFNULL`)

**BigQuery:**
- Use fully qualified table references: `project.dataset.table`
- Prefer `SAFE_DIVIDE` over raw `/` for potentially zero denominators
- Use `DATE_TRUNC` and `DATE_SUB` for date arithmetic
- Partition filter columns should always appear in `WHERE` to control scan cost

### Comments in SQL
Add a brief header comment to any query or CTE that is non-obvious:

```sql
-- Calculates monthly bad debt rate by segment, adjusted for promo credits.
-- Source: prod_finance.bad_debt_daily (Teradata), refreshed nightly.
```

---

## Website Standards

See [MAINTAIN.md](MAINTAIN.md) for the full technical guide. Key design rules:

### Design Priorities
- **Minimal and uncluttered first.** Prefer whitespace, clean typography, and fewer elements over dense layouts. When in doubt, remove rather than add.
- Do not introduce decorative elements, animations, or visual complexity that wasn't requested.
- Stay within the existing color tokens (`accent`, `surface-light/dark`, `ink-light/dark`) and the Tailwind built-in `neutral-*`, `indigo-*` and `emerald-*` scales the site already uses. Do not introduce new named colors unless explicitly asked.
- `v2.html` has its own color tokens (`paper`, `ink`, `muted`, `faint`, `rule` and a slate blue `accent`), set as CSS variables and described under Two Versions in [MAINTAIN.md](MAINTAIN.md). In v2, use those tokens, not v1's tokens or scales.
- Use existing Tailwind utility classes. Do not add custom CSS for something Tailwind can already express.

### Technology Constraints
- No build tools, no npm, no new frameworks. CDN-only.
- All content belongs in `data/portfolio.json`, not hardcoded in the page files (`index.html`, `v2.html`). The exceptions (tab title, meta description, section headings and intros, loading and error messages) are listed under Rule #1 in [MAINTAIN.md](MAINTAIN.md).
- All interactivity uses Alpine.js directives — no `document.querySelector` or manual DOM manipulation. The one exception is the existing `initScrollObserver()` in `index.html`, which selects the `.fade-section` elements for the scroll fade-in. `v2.html` has no exceptions.

---

## Communication Style
- Be concise. Skip preamble and filler.
- When stating an assumption, keep it to one sentence.
- Use code blocks for all code, SQL, and file paths.
- Reference file and line numbers when pointing to specific locations.
