# CMC addon — append to the existing README (do not replace it)

The CMC README is already in WABI style. Append the block below **before** the final
"More work" footer, and upload `assets/cmc-results.svg` alongside the existing
`assets/` files.

```markdown
## Result — 20 minutes to under 3 minutes

<div align="center">
<img src="assets/cmc-results.svg" width="100%" alt="Result: domain-join automation cut per-PC setup from about 20 minutes to under 3 minutes across 850 plus workstations">
</div>

`Join-Domain.ps1` sets DNS to the domain controller, asks for the naming fields,
renames the PC and joins the domain directly into the right OU — in one USB run.
That is the whole onboarding, no manual steps left. See
[`scripts/Join-Domain.ps1`](scripts/Join-Domain.ps1) (report chapter 4.1, annex A.1).

## How this repo maps to my profile

- **Profile:** [github.com/iliassbouchari](https://github.com/iliassbouchari) — the WABI map of all my repos.
- **Portfolio:** [iliassbouchari.github.io/cv-v2](https://iliassbouchari.github.io/cv-v2/) — the six CMC write-ups in FR/EN.
- **Timetable:** [iliassbouchari.github.io/cscn](https://iliassbouchari.github.io/cscn/) — my CSCN S5 student timetable.
```

Suggested commit message: `Add results graphic and profile links to README`
