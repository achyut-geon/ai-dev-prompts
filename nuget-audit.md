# NuGet Package Audit

Perform a NuGet package audit for this .NET solution and generate a CSV report.

**Output path**: `.claude/report/audit-report.csv`

---

## Step 1 - Gather baseline metrics

Run these in parallel from the repo root:

```bash
# Total .cs files
find . -name "*.cs" -not -path "*/obj/*" -not -path "*/bin/*" | wc -l

# Total HTTP endpoints
grep -r "\[HttpGet\]\|\[HttpPost\]\|\[HttpPut\]\|\[HttpDelete\]\|\[HttpPatch\]" . --include="*.cs" --exclude-dir={obj,bin} | wc -l

# Total public functions
grep -r "public " . --include="*.cs" --exclude-dir={obj,bin} | grep -E "public (async |static |virtual |override |abstract )?(Task|void|string|int|bool|IEnumerable|IList|List|IQueryable|object|ActionResult|IActionResult)" | wc -l
```

---

## Step 2 - Run dotnet audit commands

Run these in parallel from the repo root:

```bash
dotnet list package --deprecated
dotnet list package --outdated
dotnet list package --vulnerable
```

---

## Step 3 - Count usage per package

For each unique package surfaced in Step 2, grep the codebase to count:

- **Files affected**: `grep -rl "<namespace-or-type>" . --include="*.cs" --exclude-dir={obj,bin} | wc -l`
- **Endpoints impacted**: grep the affected files for `[HttpGet|HttpPost|HttpPut|HttpDelete|HttpPatch]` and sum
- **Functions impacted**: grep the affected files for public method signatures and sum

Derive the grep signal from the package name using this rule:

**Take the root segment of the package name and grep for `using <RootSegment>`.**

Examples: `Hangfire.Core` → `using Hangfire`, `Serilog.AspNetCore` → `using Serilog`,
`Polly` → `using Polly`, `Swashbuckle.AspNetCore` → `using Swashbuckle`.

**If the grep returns 0 results**, the package namespace likely diverges from its name.
Try the package's documented primary namespace before accepting 0 as the count.
Common divergences:
- Packages prefixed `Pomelo.*` → namespace is `Microsoft.EntityFrameworkCore`
- Packages prefixed `AWSSDK.*` → namespace is `Amazon` (e.g. `Amazon.S3`, `Amazon.SecretsManager`)
- Packages where casing differs (e.g. `xunit` → `using Xunit`)
- Packages in the `Microsoft.Extensions.*` family → grep the **full** namespace path, not just the root segment `Microsoft`. For example, `Microsoft.Extensions.Configuration.Json` → `using Microsoft.Extensions.Configuration`

**Low file counts are sometimes correct.** Packages configured at startup and consumed everywhere via a framework-provided interface (e.g. a logging framework injected as `ILogger<T>`) will legitimately show only 1–2 files with `using <Namespace>`. Accept the grep result - do not inflate counts by searching for the interface type. Classify risk using the pipeline signal rule instead.

Run all package grep counts in parallel.

---

## Step 4 - Classify Complexity and Risk

### Complexity (how hard is the change to implement)

| Level | Criteria |
|---|---|
| **High** | Breaking changes requiring code rewrites: new namespaces, changed method signatures, restructured startup/bootstrap config, full package replacement |
| **Medium** | Config or registration changes; logic largely intact; minor API adjustments needed |
| **Low** | Drop-in version bump; backward-compatible upgrade; or simply remove the `<PackageReference>` line |

### Risk (blast radius based on actual usage counts)

| Level | Criteria |
|---|---|
| **High** | Impacts >=50% of total endpoints OR >=50% of total functions |
| **Medium** | Impacts 3+ endpoints or functions, below the 50% threshold |
| **Low** | Impacts 1–2 files with 0–2 endpoints/functions, or zero code changes required |

**Signal selection:**
- If the package affects every request regardless of which endpoint is called (middleware, pipeline-level concerns): use **% of endpoints** as the primary risk signal
- If the package is used within specific classes or layers (data access, messaging, storage, resilience): use **% of functions** as the primary risk signal
- If the package must succeed at startup for the application to run at all: Risk is at minimum **Medium** even when file and function counts are low
- If the package handles encryption, session protection, or cryptographic key management at startup: treat as pipeline-level - all endpoints are affected if it fails, so use **% of endpoints** as the signal
- **Route/versioning middleware**: a package whose primary role is intercepting and routing every HTTP request (e.g. API versioning) is pipeline-level even when only 1–2 startup files carry its `using` statement. The grep measures where it is *registered*, not how many routes flow through it. Set endpoint count to the total and Risk = High. Example: `Microsoft.AspNetCore.Mvc.Versioning`.
- **Logging sinks vs. logging core**: the core logging framework package and its request-pipeline middleware are pipeline-level (host bootstrap depends on them - all endpoints are affected). Sink packages that only deliver log events to an external destination are *not* pipeline-level - a sink failure degrades log delivery but does not crash the host. Set endpoint count to 0 for sinks and Risk = Low unless the sink must succeed at startup. Example: `Serilog` and `Serilog.AspNetCore` are pipeline-level; `Serilog.Sinks.AwsCloudWatch` is a sink.

---

## Step 5 - Output CSV

Write the CSV to `.claude/report/audit-report.csv` (create the file if it does not exist, overwrite if it does). Use exactly these columns:

```
Category, Package, Current Version, Latest Version, Severity, Action,
Advisory / Alternative, Affected Projects, Files Affected, % of Files ({total}),
Endpoints Impacted, % of Endpoints ({total}), Functions Impacted,
% of Functions ({total}), Complexity, Risk
```

**Column rules:**
- `Category`: `Vulnerable` | `Deprecated` | `Outdated`
- `Action`: `Upgrade` | `Replace` | `Remove - built into runtime`
- `Severity` for Deprecated: describe runtime impact (e.g. `High: causes 405 errors on .NET 10`)
- `Latest Version`: always populate for every row - use the `--outdated` output; for Vulnerable-only packages look up the current latest on NuGet
- `Severity` for Outdated: `Major` | `Minor` based on semver gap - compare the **leading integer** of the version string (e.g. `2.x -> 3.x` is Major regardless of how small the numeric gap appears)
- Use `N/A` for function/endpoint counts where endpoint % is the more meaningful signal (cross-cutting infrastructure)
- Sort: Vulnerable -> Deprecated -> Outdated; within each category sort by Risk descending (High -> Medium -> Low)
- **Do not use em dashes (`-`) anywhere in the CSV.** Use a hyphen (`-`) as a separator mid-sentence and a colon (`:`) to introduce a qualifier after a severity label (e.g. `High: unmaintained on .NET 10` not `High - unmaintained on .NET 10`).

---

## Rules

- Run all independent bash commands in parallel
- **Vulnerable scope**: only create Vulnerable rows for packages listed under `"has the following vulnerable packages"` in the `--vulnerable` output. NU1902/NU1903 warning lines are transitive dependencies - do not create Vulnerable rows for them. Instead note the advisory URL in the `Advisory / Alternative` column of whichever direct package pulls them in
- Packages with no direct `.cs` usages (transitive or startup-only): set counts to `0`, Complexity/Risk to `Low` - unless the package must succeed at startup for the application to run, in which case Risk = `Medium`
- **Build-time-only packages** (design tools, migration tools, analyzers, code coverage, IDE targets - identifiable by `<PrivateAssets>all</PrivateAssets>` or "design"/"tools"/"analyzer" in the package name): set files=0 and counts=0. Do not inherit the file count of a sibling runtime package that shares the same namespace
- **Native-assets packages** (packages that ship only native binaries with no C# API surface - typically named `*.NativeAssets.*` or `*.NativeAssets`): a grep returning 0 files is correct and expected - do not search for alternative namespaces. Set files=0, counts=0, Complexity=Low, Risk=Low. If the `--vulnerable` output lists a transitive vulnerability that traces back to this package, note the advisory URL in the `Advisory / Alternative` column and state that upgrading this package resolves the transitive issue
- Packages flagged as `Remove - built into runtime` need zero code changes: always `Low` / `Low`
- Include packages from **all** projects in the solution - production and test projects alike. Do not skip a project because it is a test or tooling project
- Packages scoped to test projects only: `Risk = Low` regardless of count
- Packages belonging to the same SDK family or framework suite typically share the same file footprint - report the same counts for each and note they must be upgraded together as a set
- Packages whose sole purpose is generating API documentation or specs affect all endpoints by nature - use the total endpoint count but note they cover documentation only, not business logic