# Zero-Incremental-Leakage-Lost-Options

### Zero Incremental Leakage, Lost Options: The Geometry of Prospective Privacy in Tool-Using Large Language Model Agents


![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white) ![Runtime](https://img.shields.io/badge/Inference-local%20GGUF-475569) ![Integrity](https://img.shields.io/badge/Release-SHA--256-475569) ![Study scope](https://img.shields.io/badge/Study-exploratory-475569)

Research software and experimental evidence accompanying the manuscript above, prepared for *Knowledge-Based Systems*. This repository documents the sealed P10 empirical campaign executed on 12 December 2026 and its relationship to the manuscript's mathematical and computational results. It separates the executable release, the aggregate evidence and the prerequisites for a complete reproduction.

> **Central result.** A release can complete a task safely, preserve the current secret posterior on every supported outcome, and nevertheless eliminate feasible future tasks. Current disclosure alone is therefore not a sufficient state description for prospective privacy decisions.

[Download release](#download-the-versioned-release) · [Scientific overview](#scientific-overview) · [Results](#selected-results) · [Repository layout](#repository-layout) · [Reproduction](#reproduction) · [Evidence map](#evidence-map) · [Scope](#scientific-scope-and-limitations)

---

## Download the versioned release

**Version:** [`v1.0.0`](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/tag/v1.0.0) · P10 campaign of 12 December 2026.

The canonical ZIP archives are distributed as GitHub Release assets rather than committed to the Git history. Use the version-specific links below; the automatically generated GitHub source-code ZIP is not the sealed P10 engine.

| Artifact | Size (bytes) | Contents |
| --- | ---: | --- |
| [Download engine ZIP](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/download/v1.0.0/PIVOT_P10_FINAL_CAMPAIGN_ENGINE.zip) | 54,556,169 | Original executable engine, native source archives, protocols and tests |
| [Download results ZIP](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/download/v1.0.0/PIVOT_P10_PUBLIC_RESULTS.zip) | 1,950,498 | Sealed aggregate results, figures, tables and audit records |

Verify the SHA-256 digests in [Reproduction](#reproduction) before extracting either archive. The version tag identifies the distribution; it does not change the exploratory scientific status of the campaign. While the repository is private, downloads require an account with repository access.

---

## Scientific overview

PIVOT studies sequential decisions under a fixed posterior-disclosure contract. A controller chooses typed release mechanisms as requests arrive; an observer retains the complete modeled transcript. Authorization, affordability, task acceptance and privacy admissibility are distinct conditions. The controller does not inspect the realized private state before selecting a mechanism.

The privacy constraint is imposed at every supported execution prefix. For a history $h$, reference secret distribution $p_0$ and conditional secret distribution $p_h$, the disclosed information is measured in bits by

$$
d_p(h)=D_{\mathrm{KL}}(p_h\Vert p_0)\leq\eta.
$$

Incremental disclosure and the loss of guaranteed one-step task coverage in a matched continuation context $c$ are different quantities:

$$
\begin{aligned}
g(h,a)&=\mathbb E[D_{\mathrm{KL}}(p_{H'}\Vert p_h)\mid b,h,a],\\
\Delta_{\mathcal V}(h,a;c)&=\mathcal V_c(h)-\mathbb E[\mathcal V_c(H')\mid b,h,a].
\end{aligned}
$$

Here $a$ is an imposed authorized release, $H'$ its observable extension, and $b$ the declared public background. The same residual obligations, resources and privacy cap are used on both sides of the coverage comparison. The exact construction in the manuscript establishes $g(h,a)=0$ together with $\Delta_{\mathcal V}(h,a;c)>0$. This is a feasibility separation, not a new secret-sharing identity or a differential privacy result.

<p align="center">
  <img src="figures/F1_Prospective_Information_Geometry.png" alt="Exact prospective privacy witness: equal immediate disclosure and unequal continuation feasibility" width="850">
</p>
<p align="center"><em>Exact finite-state illustration from the original P10 figure export. The blocked continuation is hypothetical, not an executed privacy violation.</em></p>

### Contributions

| Research component | Established result | Conditions |
| --- | --- | --- |
| Prospective information geometry | Exact separation at zero incremental leakage; continuation-response equivalence, realizable signatures and minimal threshold obstructions; online versus task-word-informed feasibility separation | Declared finite model; uniform linear assumptions for algebraic characterizations |
| Certified continuation planning | Operational quotient conditions, exact posterior comparisons, obstruction reuse, partial-search bounds and checkable certificates | Complete modeled events, compatible operational states and sound arithmetic |
| Restricted proposal support | Distinction between initial support loss, future restriction loss and selector regret; counterfactual bounds under incomplete response maps | Task-aware mediation and committed proposal responses |

The empirical finite-population planner is not an application of the linear rank formula to mortgage records. The algebraic results, historical quotient benchmarks and native financial/agentic implementations have distinct roles.

### Mediated execution

```mermaid
flowchart LR
    A[Public request and history] --> B[Proposer]
    B --> C[Typed candidate identifiers]
    C --> D[Contract mediator and safety oracle]
    D -->|Certified safe candidates| E[First-safe or prospective selector]
    E --> F[Trusted executor]
    F --> G[Declared observable events]
    G --> A
    D -->|No executable safe proposal| H[Refusal / termination]
```

The LLM is a proposer, not a privacy oracle. The evaluator knows the simulated task contract and validates the proposed task and candidate list. Only the trusted executor evaluates the approved private payload. Prospective selection ranks currently safe candidates using full-catalogue continuation values; it does not silently recover omitted candidates. A safe local selection need not be optimal when later proposals restrict the available actions.

## Selected results

The results below are taken from the manuscript and sealed aggregate export. All gains and loss bounds are in percentage points (pp), unless specified otherwise.

| Evaluation | Result | Interpretation |
| --- | ---: | --- |
| Historical residual population quotient | 532 → 112 expanded states | 78.9% reduction over seven fully resolved exact pairs among 16 eligible instances |
| Historical residual population quotient | 923,119 → 65,139 proof bytes | 92.9% reduction on those same pairs; not end-to-end speedup |
| Equal-cost attestation, B2 | +10.772 pp exact reference-value gain | Horizon two, one-bit cap, unchanged obligations and resources |
| Equal-cost attestation, B2 | +10.443 pp paired completion gain | 1,024 evaluation clusters, equal-stratum weighting |
| Qwen3-8B, prospective minus first-safe | [0.189, 0.581] pp | Paired identification interval on 512 workflows |
| Qwen3-4B, prospective minus first-safe | 0.000 pp | No observed selector improvement on the same bank |

Deterministic proposers achieve higher completion at fixed selector on the constructed request bank. All 20 final request texts occur in the TF-IDF prototype bank; this comparison does not establish generalization to unseen language. Under controlled financial proposal restrictions, the paired prospective-minus-myopic contrast is negative for both reference laws. These results are retained because they identify the limits of ranking candidates by full-catalogue values.

### Losses from unavailable future proposals

At a resolved root, the declared-law values satisfy

$$
0 \leq J_P \leq {J_R^*} \leq {Q_{\mathrm{cand}}^*} \leq {Q_{\mathrm{full}}^*} \leq 1.
$$

Here ${Q_{\mathrm{full}}^*}$ is the optimal full-catalogue value, ${Q_{\mathrm{cand}}^*}$ restricts only the current action to safe proposed candidates, ${J_R^*}$ is optimal under the committed proposal restrictions throughout, and $J_P$ is the implemented selector's value under those restrictions. The full-catalogue gap decomposes as

$$
\begin{aligned}
{Q_{\mathrm{full}}^*} - J_P
&= \underbrace{{Q_{\mathrm{full}}^*} - {Q_{\mathrm{cand}}^*}}_{G_{\mathrm{support}}} \\
&\quad + \underbrace{{Q_{\mathrm{cand}}^*} - {J_R^*}}_{G_{\mathrm{future}}} \\
&\quad + \underbrace{{J_R^*} - J_P}_{R_{\mathrm{policy}}}.
\end{aligned}
$$

Under a partially observed committed response map, a valid enclosure $L_R \leq {J_R^*} \leq U_R$ gives

$$
G_{\mathrm{future}} \in [{Q_{\mathrm{cand}}^*} - U_R,\; {Q_{\mathrm{cand}}^*} - L_R].
$$
| Metric | Qwen3-8B | Qwen3-4B |
| --- | ---: | ---: |
| Initial support loss, weighted mean (pp) | 0.018 | 0.000 |
| Future restriction loss, weighted mean (pp) | [0.439, 37.490] | [1.894, 38.824] |
| Roots with positive certified future-loss lower bounds | 51 / 512 | 114 / 512 |
| Counterfactual acquisitions completed | 1,024 | 1,021 |
| Unweighted mean restricted-optimum interval width, initial → final (pp) | 40.765 → 37.040 | 40.897 → 36.919 |

<p align="center">
  <img src="figures/F8_Anytime_Counterfactual_Identification.png" alt="Evolution of counterfactual identification bounds and positive future-loss certificates" width="850">
</p>
<p align="center"><em>Counterfactual identification under MASS-FIRST, original P10 export. Intervals describe incomplete identification, not sampling uncertainty.</em></p>

Positive lower endpoints establish loss under the declared response-map experiment. The wide, overlapping intervals do not identify the exact loss magnitudes, rank the models or establish the dominance of future restriction loss over selector regret. Marginal bounds share latent values; their endpoints cannot be added independently. Rounded displays are not outward-rounded numerical certificates: use the rational endpoints in the CSV files for exact comparisons.

## Experimental campaign

| Component | Executed design / recorded accounting |
| --- | --- |
| Reference laws | B1: frozen 2022 TRAIN policies; B2: reoptimized 2023 archive-reference policies |
| Reference rows | 50,000 per stratum, five strata, per reference law; multiplicities retained |
| Financial evaluation | 2,048 clusters, 1,024 per horizon; 25 caps; seven contract variants |
| Financial schedule | 1,750 value cells; 6,500 policy cells; 1,331,200 scheduled outcomes |
| CPU accounting | 20 completed jobs; 1,291,400 native trajectory evaluations; 223 UNKNOWN outcomes; zero NOT_RUN |
| Agentic evaluation | 512 common workflows, 256 per horizon; eight arms per model label |
| Agentic schedule | 8,192 scheduled and replayed trajectories (2,048 LLM and 6,144 control slots) |
| Language models | Local Qwen3-8B (primary), Qwen3-4B (diagnostic) |
| Physical model calls | 6,904 = 4,813 policy generations + 2,045 counterfactual calls + 46 technical probes |
| Sensitivity | Five paired stratified 80% subsamples of fixed workflows, no new model generations |
| Publication export | Eight figure families (CSV, PDF, PNG, SVG); seven main LaTeX table blocks and detailed CSV data |

The 2023 reference law is reused. The new evaluation clusters exclude the 640 previously evaluated P8 clusters, and the financial and agentic banks are mutually disjoint. Clusters are normalized record signatures, not person identifiers or a national probability sample. Scheduled outcomes, repeated policy evaluations and repeated control slots are not independent observations. Native trajectory computations can be reused across scheduled configurations, so the two CPU counts are not interchangeable.

### Data and contracts

The study uses disclosure-modified Home Mortgage Disclosure Act (HMDA) loan/application records. The protected attribute is a discretized income band. Evidence and reporting tasks, recipients, acceptance rules, costs and arrival distributions are simulated. The manuscript's Appendix A specifies eligibility, normalization, band cut points and event semantics.

- [HMDA national loan-level snapshots](https://ffiec.cfpb.gov/data-publication/snapshot-national-loan-level-dataset)
- [HMDA public field documentation](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields/)
- [DataLumos V1 archival source (DOI: 10.3886/E234943V1)](https://doi.org/10.3886/E234943V1)

`TABLE_DATA/T1_provenance.csv` identifies the archived bytes used. The historical 2022 raw-to-prepared replay succeeded; the 2023 run uses previously prepared files rather than a new raw replay. Neither archive's identity was authenticated against an official snapshot. A current download with the same activity year is not necessarily the same experimental input.

## Repository layout

The Git repository contains the documentation and two figure previews in `figures/`. The versioned archives are attached to the GitHub release. The following tree describes the local workspace after downloading and extracting the two archives; `archives/`, `engine/` and `results/` need not be committed to Git. Archive names are normalized for convenience; their bytes must remain unchanged. The figure previews are separate copies of the original PNG assets and do not modify the sealed result tree.

```text
.
├── README.md
├── figures/                          # Git-tracked figure previews
│   ├── F1_Prospective_Information_Geometry.png
│   └── F8_Anytime_Counterfactual_Identification.png
├── archives/                        # downloaded release assets (local)
│   ├── PIVOT_P10_FINAL_CAMPAIGN_ENGINE.zip
│   └── PIVOT_P10_PUBLIC_RESULTS.zip
├── engine/                           # extracted, immutable source release
│   ├── README.md                     # original technical operating guide
│   ├── QUALIFICATION.md              # development-time qualification record
│   ├── MANIFEST.json
│   ├── requirements.txt
│   ├── RUN_FINAL.ps1
│   ├── run_final.py
│   ├── campaign_common.py
│   ├── prepare.py
│   ├── cpu_campaign.py
│   ├── gpu_campaign.py
│   ├── sensitivity.py
│   ├── aggregate_audit.py
│   ├── publication.py
│   ├── tests.py
│   ├── evidence/                    # selected historical evidence
│   ├── native/                      # exact nested native source archives
│   └── protocol/                    # scope, schedules and original locks
└── results/                          # extracted, sealed aggregate export
    ├── MANIFEST.json
    ├── SCIENTIFIC_STATUS.json
    ├── AGGREGATE_AUDIT.json
    ├── REPRODUCIBILITY_LOCK.json
    ├── ARCHIVE_FINAL_SCOPE.json
    ├── CLAIM_TO_EVIDENCE.csv
    ├── HISTORICAL_SOURCE_REGISTER.json
    ├── FIGURE_INDEX.csv
    ├── CAPTIONS.md
    ├── FIGURE_DATA/
    ├── FIGURES_SIGNATURE/
    ├── TABLE_DATA/
    └── LATEX_TABLES/
```

`engine/native/` contains the exact P9-F2 offline integration and P9-F3 native bridge archives. They encapsulate earlier implementations rather than replacing them with new approximations. The outer P10 engine orchestrates these components, binds the experimental inputs, preserves the execution ledger and generates aggregate publication artifacts.

**Keep this repository README outside `engine/`.** `release()` checks both the SHA-256 manifest and the complete source inventory. Replacing the original technical README, adding files to that tree or changing tracked line endings can invalidate the release. Preserve the ZIP archives as the canonical byte-identical artifacts.

## Reproduction

Three levels of reproduction are distinguished. Reading the aggregate evidence and running the contract tests do not require private reference populations or LLM weights. Full campaign reproduction requires the original locked local inputs; the two public archives alone are not a standalone end-to-end replication package.

### 1. Verify and extract the release

From the [versioned release](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/tag/v1.0.0), download both attached ZIP files into a local `archives/` directory, retaining the exact names shown above. If the repository is private, use your authenticated browser to download the assets. Once the repository is public, the following PowerShell commands offer an alternative download method from the repository root (no GitHub token required).

```powershell
$ErrorActionPreference = 'Stop'
$release = 'https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/download/v1.0.0'
New-Item -ItemType Directory -Path .\archives -Force | Out-Null
foreach ($name in @('PIVOT_P10_FINAL_CAMPAIGN_ENGINE.zip', 'PIVOT_P10_PUBLIC_RESULTS.zip')) {
    $destination = Join-Path .\archives $name
    if (-not (Test-Path -LiteralPath $destination)) {
        Invoke-WebRequest -UseBasicParsing -Uri "$release/$name" -OutFile $destination
    }
}
```

Whether downloaded in the browser or via PowerShell, verify both original archives before extraction. Run the following from the repository root, using fresh extraction directories.

```powershell
$ErrorActionPreference = 'Stop'
$archives = (Resolve-Path .\archives).Path
$engineZip = Join-Path $archives 'PIVOT_P10_FINAL_CAMPAIGN_ENGINE.zip'
$resultZip = Join-Path $archives 'PIVOT_P10_PUBLIC_RESULTS.zip'

$expected = @{
    $engineZip = 'fe116b2d4ef2855d96d947e91d58fef9d2d2004c58ca6ddf83be40551f40a7a8'
    $resultZip = '55b5f583a697fc99f034912276e58a1b53af3175ff3902c34e80b86308ea7cb5'
}
foreach ($path in $expected.Keys) {
    $actual = (Get-FileHash -LiteralPath $path -Algorithm SHA256).Hash.ToLowerInvariant()
    if ($actual -ne $expected[$path]) { throw "ARCHIVE_HASH_MISMATCH: $path" }
    Write-Host "SHA256 PASS: $path"
}
if ((Test-Path .\engine) -or (Test-Path .\results)) {
    throw 'Use fresh extraction directories or verify the existing trees separately.'
}
Expand-Archive -LiteralPath $engineZip -DestinationPath .\engine
Expand-Archive -LiteralPath $resultZip -DestinationPath .\results
```

The following manifest digests additionally identify the source and publication inventories:

| Manifest | SHA-256 |
| --- | --- |
| `engine/MANIFEST.json` | `408dc8a1b7a2b7265a7871a9a0e483fd05d1e2deb857cf4e51e42959bc094194` |
| `results/MANIFEST.json` | `d351aa9447f708278c3e06a7476287bfa9f49b598bc5853d05deb86fe3034d11` |

Verify the extracted trees with Python 3.11 or later (standard library only). Execute from the repository root:

```powershell
@'
import hashlib
import json
from pathlib import Path

expected = {
    "engine": "408dc8a1b7a2b7265a7871a9a0e483fd05d1e2deb857cf4e51e42959bc094194",
    "results": "d351aa9447f708278c3e06a7476287bfa9f49b598bc5853d05deb86fe3034d11",
}
for name, digest in expected.items():
    root = Path(name)
    raw = (root / "MANIFEST.json").read_bytes()
    if hashlib.sha256(raw).hexdigest() != digest:
        raise SystemExit(f"MANIFEST_DRIFT: {name}")
    manifest = json.loads(raw)
    actual = {p.relative_to(root).as_posix() for p in root.rglob("*")
              if p.is_file() and p.name != "MANIFEST.json"
              and "__pycache__" not in p.parts}
    if actual != set(manifest):
        raise SystemExit(f"INVENTORY_DRIFT: {name}")
    for relative, expected_hash in manifest.items():
        p = root / relative
        if p.is_symlink() or hashlib.sha256(p.read_bytes()).hexdigest() != expected_hash:
            raise SystemExit(f"FILE_DRIFT: {p}")
    print(f"{name}: {len(manifest)} files verified")
'@ | python -B -X utf8 -
if ($LASTEXITCODE -ne 0) { throw 'MANIFEST_CHECK_FAILED' }
```

Expected verified inventories: 43 engine files and 70 public result files, excluding the manifests themselves. These checks establish byte integrity, not the validity of the scientific assumptions or official data provenance.

### 2. Run the lightweight contract tests

Python 3.11+ is required. The declared Python dependencies for the campaign are `matplotlib>=3.8` and `psutil>=5.9`.

```powershell
python -m pip install -r .\engine\requirements.txt
python -B -X utf8 .\engine\tests.py
if ($LASTEXITCODE -ne 0) { throw 'P10_TESTS_FAILED' }
```

The 12 tests cover schedules and denominators, fixed budgets, unresolved-outcome bounds, checkpoint integrity, subsample seeds, historical protocol locks and selected historical semantic counts. They require neither a GPU nor HMDA records nor model calls. The expected terminal result is `Ran 12 tests ... OK`. These tests do not independently reproduce the mathematical proofs, the complete experimental campaign or the live inference runtime.

### 3. Inspect the aggregate numerical evidence

The following standard-library example reads the exact rational endpoints behind the paired selector contrasts and the future-loss bounds. It makes no model calls and does not change the sealed result files.

```powershell
@'
import csv
from fractions import Fraction
from pathlib import Path

root = Path("results/TABLE_DATA")

def pp(x):
    return f"{float(100 * Fraction(x)):.3f}"

with (root / "T6_paired_contrasts.csv").open(encoding="utf-8-sig", newline="") as f:
    for r in csv.DictReader(f):
        if r["a"] == "LLM_PIVOT" and r["b"] == "LLM_CUM_EXACT":
            print(r["model"], "selector contrast (pp):", pp(r["L"]), pp(r["U"]))

with (root / "T7_loss_decomposition.csv").open(encoding="utf-8-sig", newline="") as f:
    for r in csv.DictReader(f):
        if r["component"] == "future":
            print(r["model"], "future loss (pp):", pp(r["weighted_L"]), pp(r["weighted_U"]))
'@ | python -B -X utf8 -
```

The displayed results should agree with the corresponding values in [Selected results](#selected-results). Aggregate inspection is not the native replay: `aggregate_audit.py` and the publication stage require the sealed run directory, including nonpublic audit inputs.

### 4. Full campaign: Windows and locked local inference

The recorded campaign ran on Windows PowerShell 5.1 with Anaconda Python and an NVIDIA RTX 3060 Laptop GPU. Local Q4_K_M GGUF models were served with llama.cpp build 12474, a 4,096-token context, at most 256 generated tokens per call, temperature zero and four CPU threads. The historical layer offloads were 16/37 for Qwen3-8B and 37/37 for Qwen3-4B. Hardware-dependent latency and memory measurements must not be interpreted as a controlled model-size comparison.

The exact local runtime, including weights, binaries, grammar and configuration identified by the runtime lock, is required. No external API key, automatic model download or automatic HMDA download is used by this launch path. The Python requirements alone do not reconstruct that environment.

| Launcher argument | Required local input |
| --- | --- |
| `-P0` | Original prepared 2022 TRAIN/DEV directory containing `PREPARED.json` and its bound artifacts |
| `-Freeze` | Original frozen TRAIN policy directory containing `FREEZE_MANIFEST.json` and frozen objects |
| `-Runtime` | Original `RUNTIME_LOCK.json`, with the exact referenced local weights and runtime assets |
| `-ValPrepared` | Original prepared 2023 archive directory containing `PREPARED_MANIFEST.json`, `PREPARED.json` and bound population files |
| `-Out` | Dedicated output directory outside all source and input trees |

The required historical manifests have the following pinned SHA-256 identities:

```text
PREPARED.json (P0)       4b7b8f28bb5e8c25abe459bbc458c15592afd3abeb26713bdd9ea4556606dcf1
FREEZE_MANIFEST.json     bfff69062609345167d3767f76b53ca629345da12c4ae79f17fb091d11e11dfc
RUNTIME_LOCK.json        071aaf6c73ee2d9103598f8393e6e65c565fede9c7cf08d4701e0639f124a77b
PREPARED_MANIFEST.json   0ab147a48a2baecdcb113b5e88488c19a3ed8b307541e2d911b6d738b98544a3
```

These files are necessary but not sufficient: the artifacts they bind must also match. They are not supplied as reconstructible populations or runtime binaries in the public P10 aggregate ZIP. If unavailable, restrict reproduction to the public evidence and software checks. Do not generate substitute locks or silently replace a historical snapshot.

Set the paths below to the actual verified local inputs. Close any running historical model server before starting. Use the same `-Out` for an interrupted run.

```powershell
$ErrorActionPreference = 'Stop'
$python = Join-Path $env:USERPROFILE 'anaconda3\python.exe'
$documents = Join-Path $env:USERPROFILE 'Documents'
$source = (Resolve-Path .\engine).Path

# Set these to the original, hash-matching local inputs.
$p0 = 'C:\path\to\prepared_2022'
$freeze = 'C:\path\to\frozen_TRAIN'
$runtime = 'C:\path\to\RUNTIME_LOCK.json'
$valPrepared = 'C:\path\to\prepared_2023'
$out = Join-Path $documents 'PIVOT_P10_REPRODUCTION'

$env:PYTHONDONTWRITEBYTECODE = '1'
$env:PYTHONHASHSEED = '0'
$env:PYTHONUTF8 = '1'
Remove-Item Env:CUDA_VISIBLE_DEVICES -ErrorAction SilentlyContinue

& $python -B -X utf8 -c "import sys, psutil, matplotlib; assert sys.version_info >= (3, 11)"
if ($LASTEXITCODE -ne 0) { throw 'PYTHON_PREFLIGHT_FAILED' }
& nvidia-smi
if ($LASTEXITCODE -ne 0) { throw 'GPU_PREFLIGHT_FAILED' }

$launcher = Join-Path $source 'RUN_FINAL.ps1'
& (Join-Path $PSHOME 'powershell.exe') `
    -NoProfile -ExecutionPolicy Bypass -File $launcher `
    -Stage all -DataMode Archive2023 -Python $python `
    -Documents $documents -P0 $p0 -Freeze $freeze `
    -Runtime $runtime -ValPrepared $valPrepared -Out $out
if ($LASTEXITCODE -ne 0) { throw "P10_INCOMPLETE: preserve $out and inspect logs" }
```

The process-scoped PowerShell execution-policy option applies to the verified local launcher. It does not change the machine-wide policy. A new execution is not assumed to regenerate identical LLM outputs or an identical result ZIP; the historical committed response map defines the original experiment. Do not use the unexecuted 2024 alternative as a substitute for the reported 2023 campaign.

### Campaign stages and recovery

```text
Runtime preflight → Population preparation and seal
                  → Native CPU → CPU replay audit
                  → Native GPU + counterfactual acquisition → GPU/E5 replay audit
                  → Fixed-bank sensitivity → Aggregate audit and publication seal
```

| Public `-Stage` | Purpose |
| --- | --- |
| `all` | Complete sequence above |
| `prepare` | Runtime preflight and population preparation |
| `cpu` | Preparation, native financial campaign and replay |
| `gpu` | Native agentic campaign, E5 acquisition and replay |
| `publish` | Sensitivity and audited publication; requires the preceding evidence |
| `terminal` | Irreversible disposition of an incomplete run, subject to auditability |

The original source and configuration locks must remain immutable. Logs are written to `logs/CAMPAIGN.log` and timestamped stage logs; CPU jobs are checkpointed in `private/cpu_jobs`, while `gpu.sqlite` records model-call intentions, committed responses, episodes and acquisitions. Exact committed keys are not dispatched again.

After an ordinary failure, preserve the output directory and rerun the same command with the same `-Out` only if no uncertain model-call intent remains. Audited stages can be reused. For an interrupted open session, `-RecoverOpen` is appropriate only after the previous server has exited and inspection establishes that there are no uncertain intents or incomplete probe pairs. It consumes the available restart/probe reserve. Never edit counters, delete a ledger or start a replacement cohort to bypass a failed run. If continuation cannot be justified, consult the original `engine/README.md` for the terminal procedure; invalid evidence can also prevent terminal publication.

### 5. Verify the campaign's final seal

After a successful publication stage, `FINAL_SEAL.json` binds the generated public ZIP to the audited population, CPU and GPU outputs. With `$out` still set to the completed run directory:

```powershell
$seal = Get-Content -LiteralPath (Join-Path $out 'FINAL_SEAL.json') -Raw | ConvertFrom-Json
$public = Join-Path $out 'PIVOT_P10_PUBLIC_RESULTS.zip'
$digest = (Get-FileHash -LiteralPath $public -Algorithm SHA256).Hash.ToLowerInvariant()
if ($digest -ne $seal.public_zip_sha256) { throw 'PUBLIC_RESULTS_HASH_MISMATCH' }
$seal | ConvertTo-Json -Depth 10
```

The original run recorded the following dispositions:

| Record | Historical status |
| --- | --- |
| CPU native replay | `CPU_NATIVE_REPLAY_PASS` |
| GPU native replay | `GPU_NATIVE_REPLAY_PASS` |
| Aggregate arithmetic audit | `ARITHMETIC_REPLAY_PASS_NOT_INDEPENDENT_HUMAN_REVIEW` |
| Publication seal | `ARCHIVE_LIMITED_FINAL_PUBLICATION_OUTPUTS_GENERATED_NOT_CONFIRMATION` |

The final seal explicitly retains `final_ready`, `semantic_admission`, `confirmation_authorized`, `validation_authorized`, `external_authorized`, `reserved_language_authorized` and `official_snapshot_authentication` as `false`. A successful technical run does not change these scientific admission states.

## Evidence map

The public export preserves the original P10 asset identifiers F1–F8 and T1–T7. The condensed manuscript (V9) retains a subset, with its own sequential figure and table numbering. Its reformatted figures and tables are not necessarily byte-identical to the original export. Numerical CSVs, especially rational endpoint columns, remain the reference for aggregate values.

| Question / evidence | Public export (relative to `results/`) | Role in manuscript V9 |
| --- | --- | --- |
| RQ1: zero incremental leakage and coverage | `FIGURE_DATA/F1_Prospective_Information_Geometry.csv` | Exact witness; Fig. 4, Appendix B |
| RQ2/RQ4: structural compression | `TABLE_DATA/T3_certified_quotients.csv`, F2 CSV | Historical matched-quality benchmarks; Table 2 |
| RQ5: comparable-leakage coverage | `FIGURE_DATA/F3_Matched_Leakage_Temporal_Transfer.csv`, `TABLE_DATA/T4_all_exact_values.csv` | Fig. 1; 125 unique cells, 28 jointly eligible; not an exact zero-leakage financial witness |
| RQ5: catalogue augmentation | `TABLE_DATA/T4_restoration.csv`, `TABLE_DATA/T4_policy_pairs.csv`, F4 CSV | Fig. 2 and Table 3; exact values and paired contrasts |
| Reference-law diagnostics | F5 CSV and `TABLE_DATA/T5_reference_shift.csv` | **Provisional; excluded from V9 pending shadow-history audit** |
| RQ6: agentic completion | `TABLE_DATA/T6_language_and_policy.csv`, `TABLE_DATA/T6_paired_contrasts.csv`, F6 CSV | Table 4; matched selector/proposer comparisons |
| RQ6: local support attribution | `TABLE_DATA/T7_context_counts.csv`, F7 CSV | Fig. 5, Appendix B; conditional counts on reached contexts |
| RQ6: counterfactual losses | `TABLE_DATA/T7_loss_decomposition.csv`, `TABLE_DATA/T7_e5_accounting.csv`, F8 CSV | Fig. 3 and Table 5; partial identification |
| Provenance and sensitivity | T1, T2 and `TABLE_DATA/T7_sensitivity_5_seeds.csv` | Design, source identities and paired subsample sensitivity |

RQ3's online versus word-informed separation is a mathematical result in Section 4, not a new empirical LLM benchmark. The archive's `CLAIM_TO_EVIDENCE.csv` retains historical development evidence and original protocol terminology; it is not an updated claim register for every V9 result. In particular, historical `CONF` identifiers are schedule labels, not evidence that the reserved confirmatory protocol was executed. Current aggregate values and their scope are recorded in the corresponding CSVs and `SCIENTIFIC_STATUS.json`.

## Scientific scope and limitations

The executed scope is `AUTHOR_DIRECTED_ARCHIVE_LIMITED_FINAL_EXPLORATORY`.

1. Privacy and decision certificates are relative to the specified observer, reference law, exogenous task process and complete modeled events. They do not establish differential privacy, protection against unmodeled channels, prompt injection or unrestricted natural-language disclosures.
2. Mortgage contracts are simulated. The evaluation does not support conclusions about real lending decisions, actual privacy violations, regulatory compliance or national borrower populations.
3. No independently authenticated official snapshot, reserved-language admission, independent temporal confirmation or external validation was established. The 2024 execution path is not a reported end-to-end experiment.
4. Local model responses are committed within the experiment. The authored request bank, task-aware mediator and prototype overlap restrict the linguistic conclusions. A new generation experiment may yield different responses.
5. The five sensitivity seeds (`2026121201`–`2026121205`) resample the same fixed bank. They are neither five independent training or inference runs nor confidence intervals. `UNKNOWN` and `NOT_RUN` retain their scheduled denominator and contribute unresolved outcome intervals, rather than being silently counted as failures or removed.
6. F5/T5 are preserved for provenance but are not relied upon as validated results in the manuscript. The unresolved shadow-history diagnostic requires further audit before those rates can be interpreted.
7. Hash verification, software tests and native arithmetic replay are separate from independent human review of the mathematical proofs, contracts and scientific conclusions.

## Data availability and responsible release

### Original data sources and provenance

The empirical evaluation uses publicly available, disclosure-modified loan/application records collected under the Home Mortgage Disclosure Act (HMDA). The source data originate from the Consumer Financial Protection Bureau (CFPB) and are accessible through the versioned DataLumos archive maintained by the Inter-university Consortium for Political and Social Research (ICPSR), University of Michigan.

**Dataset reference:** Consumer Financial Protection Bureau. (2025). *HMDA Public Data (Starting in 2017)*. DataLumos, Version V1, published October 29, 2025.

**Persistent identifier:** [https://doi.org/10.3886/E234943V1](https://doi.org/10.3886/E234943V1)

The experimental campaign uses the following archived files:

| Activity year | Original archive | File size | Experimental role | Source |
| --- | --- | ---: | --- | --- |
| 2022 | `2022_public_lar_csv.zip` | 837.1 MB | Historical reference populations and frozen TRAIN policies (B1) | [DataLumos — 2022 archive](https://www.datalumos.org/datalumos/project/234943/version/V1/view?path=/datalumos/234943/fcr:versions/V1/HDMA-public-data--starting-in-2017-/data/snapshot/2022_public_lar_csv.zip&type=file) |
| 2023 | `2023_public_lar_csv.zip` | 595.6 MB | Archive reference populations and exploratory financial and agentic evaluation (B2) | [DataLumos — 2023 archive](https://www.datalumos.org/datalumos/project/234943/version/V1/view?path=/datalumos/234943/fcr:versions/V1/HDMA-public-data--starting-in-2017-/data/snapshot/2023_public_lar_csv.zip&type=file) |

Additional documentation is available from the original HMDA publication platform:

- [HMDA national loan-level datasets](https://ffiec.cfpb.gov/data-publication/snapshot-national-loan-level-dataset)
- [HMDA public loan/application register field definitions](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields/)

The exact archival input identities and associated provenance information are recorded in `TABLE_DATA/T1_provenance.csv` within the versioned aggregate results package. The corresponding preparation and reproducibility manifests bind the historical computational inputs.

The 2022 raw-to-prepared replay was completed successfully. The 2023 campaign uses previously prepared archival populations. Neither archived snapshot was independently authenticated against the original official publication. Consequently, a newly downloaded file bearing the same activity year must not be assumed to reproduce the historical experimental input without verification.

The mortgage evidence and reporting contracts, task arrivals, acceptance predicates, disclosure mechanisms and resource constraints are simulated research constructs. The evaluation does not reproduce actual lending procedures or assess individual borrowers.

### Released research artifacts

The versioned [PIVOT v1.0.0 release](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/tag/v1.0.0) provides the following artifacts:

| Artifact | Contents |
| --- | --- |
| [Experimental engine](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/download/v1.0.0/PIVOT_P10_FINAL_CAMPAIGN_ENGINE.zip) | Version-locked source code, computational components, experimental protocols and verification routines |
| [Aggregate scientific results](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/download/v1.0.0/PIVOT_P10_PUBLIC_RESULTS.zip) | Numerical evidence, figure data, publication tables, provenance records and audit manifests |
| [SHA-256 checksums](https://github.com/phdPokou/Zero-Incremental-Leakage-Lost-Options/releases/download/v1.0.0/SHA256SUMS.txt) | Cryptographic fingerprints of the original distributed archives |

The original HMDA archives are obtained separately from their archival provider rather than redistributed through this repository.

### Responsible data handling

The aggregate results package is designed to exclude individual source records, prepared private populations, raw request and response journals, cluster identifiers and machine-local execution paths.

The original engine contains nested computational archives and historical evidence, whose redistribution remains subject to applicable permissions. The complete execution directory, private intermediate artifacts, inference ledgers and machine-specific runtime configurations are not included as public research outputs.

Cryptographic integrity verification establishes artifact identity; it does not establish data anonymization, redistribution authorization or scientific validity.

### Reproducibility conditions

The released artifacts support source inspection, software contract testing, integrity verification and aggregate numerical analysis without requiring access to individual HMDA records or language model weights.

Complete computational reproduction additionally requires the original locked reference populations, frozen policies, preparation artifacts and local inference assets specified in the reproduction instructions. Access to the raw HMDA archives is necessary for reconstructing data preparation but is not sufficient to recover every historical experimental input.

The reported results correspond to an archive-limited exploratory evaluation. Neither independent temporal confirmation nor external validation is claimed.

Access to the source datasets and redistribution of derived artifacts remain subject to the applicable terms of their respective providers. Availability of the research artifacts does not imply a license to redistribute third-party software, model weights or source datasets.
