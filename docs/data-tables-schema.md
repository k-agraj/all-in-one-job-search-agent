# n8n Data Tables Schema

Create these two **Data Tables** in your n8n instance before running the workflow.

> **Note:** n8n automatically creates `id`, `createdAt`, and `updatedAt` on every Data Table — do **not** add those columns manually.

---

## 1. `job_search_profile`

Stores your candidate profile, canonical resume, target companies, and filtering rules.

| Column Name | Type | Description |
|---|---|---|
| `profileKey` | `string` | Set to `"default"` for your primary profile |
| `fullName` | `string` | Your full name |
| `targetRoles` | `string` | Comma-separated target job titles |
| `locationPreference` | `string` | Commutable cities/regions and remote/hybrid rules |
| `seniorityLevel` | `string` | e.g., `Senior, Staff, Principal` |
| `mustHaves` | `string` | Required skills, domains, or role attributes |
| `dealbreakers` | `string` | Exclusions (e.g., non-commutable hubs, clearance required) |
| `minSalary` | `string` | Minimum base compensation (e.g., `$140,000+`) |
| `minFitScore` | `number` | Minimum fit score (`0–100`) to shortlist (e.g., `75`) |
| `canonicalResumeMd` | `string` | Your full base resume in Markdown |
| `notes` | `string` | Any extra instructions for tailoring or search |
| `priorityCompanies` | `string` | Comma-separated Priority Preference companies |
| `topTargetCompanies` | `string` | Comma-separated Top Target companies |
| `nearbyEmployers` | `string` | Comma-separated local HQ employers |
| `preferredBoards` | `string` | Preferred job boards, ATS domains, and startup boards |

### Sample Row (`profileKey = "default"`)

```json
{
  "profileKey": "default",
  "fullName": "Jane Doe",
  "targetRoles": "Staff Software Engineer, Principal AI Architect, Engineering Manager",
  "locationPreference": "Remote or Hybrid within daily commute of Boston / Framingham, MA",
  "seniorityLevel": "Senior, Staff, Principal",
  "mustHaves": "TypeScript, Python, Cloud Architecture, LLM/AI Systems",
  "dealbreakers": "Onsite outside commutable area, unpaid equity-only roles",
  "minSalary": "$140,000",
  "minFitScore": 75,
  "canonicalResumeMd": "# Jane Doe\nBoston, MA | jane@example.com\n\n## Summary\n...",
  "notes": "Prioritize roles posted in the last 24 hours.",
  "priorityCompanies": "Capital One, Mastercard, Fidelity Investments, State Street, BNY, MassMutual, Liberty Mutual, John Hancock, JPMorgan Chase",
  "topTargetCompanies": "Datadog, HubSpot, Klaviyo, Wayfair",
  "nearbyEmployers": "TJX, Bose, Staples, MathWorks",
  "preferredBoards": "linkedin.com/jobs, indeed.com, glassdoor.com, ziprecruiter.com, simplyhired.com, wellfound.com, workatastartup.com, f6s.com, startup.jobs, builtin.com"
}
```

---

## 2. `job_search_tracker`

Tracks every shortlisted, applied, or skipped job so the agent never sends duplicates. Leave empty when creating; the agent populates rows automatically via `save_tracked_job`.

| Column Name | Type | Description |
|---|---|---|
| `jobKey` | `string` | Unique slug key (used for upsert matching) |
| `title` | `string` | Job title |
| `company` | `string` | Company name |
| `location` | `string` | Job location |
| `jobUrl` | `string` | Direct HTTPS URL to the job posting |
| `source` | `string` | Source board or ATS domain |
| `sourceBucket` | `string` | `Priority`, `Top Company`, `Nearby Employer`, `Startup`, or `Job Board` |
| `fitScore` | `number` | Fit score (`0–100`) |
| `fitSummary` | `string` | Concise fit rationale |
| `companyResearch` | `string` | Company & team research summary |
| `tailoredResumeMd` | `string` | Tailored resume in Markdown |
| `status` | `string` | `shortlisted`, `applied`, `skipped`, `rejected` |
| `notifiedAt` | `date` | Timestamp when emailed |
| `appliedAt` | `date` | Timestamp when applied |
| `atsScore` | `number` | ATS pre-submit keyword match score (`0–100`) |
| `missingKeywords` | `string` | Missing or weak ATS keywords |
| `salaryBenchmark` | `string` | 5-site salary benchmark summary |
