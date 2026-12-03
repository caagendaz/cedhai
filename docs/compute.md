# Compute Options

Verified against official sources on 2026-12-03. Quotas, promotions, eligibility,
and capacity can change. No accounts, billing upgrades, or machines were created.

## Actual Workload

The model has 12,354 parameters. XMage is a Java CPU workload, with a configured
maximum heap of 3 GB. Each game recompiles the bridge and starts a JVM; games run
sequentially against one engine database. The expansion controller explicitly
selects CPU training, so merely attaching a GPU will not change its execution.

The first returned evaluation reports 20 games and 30,335 decisions over 2,896.57
seconds: 48.3 minutes total, averaging 2.4 minutes per game including startup,
storage, and bookkeeping. No CPU/GPU utilization or phase-level profile exists.
Inference from the implementation: prioritize simulation throughput and overhead
before larger accelerators. GPUs do not accelerate XMage's rules. Rules coverage,
data quality, and genuine self-play RL are also unfinished, independent of compute.

## Free And Limited Options

### Kaggle

Free notebook CPU/GPU capacity is a useful additional pool; inspect the account's
current quota rather than treating a published allowance as guaranteed. Official
docs describe an experimental, limited-time Colab-linking benefit: eligible Pro
users can receive 15 extra weekly GPU hours, or 30 for Pro+, without spending
Colab units. Verify that the dashboard actually grants it; an arbitrary paid
Google plan is not proof of eligibility.
[Official notebook documentation](https://www.kaggle.com/docs/notebooks).

Our trainer can target Kaggle storage paths. The full runner assumes `/content`
and Drive, so it needs adaptation, internet/package checks, and a real preflight.
No Kaggle execution has been verified for this project.

### Lightning AI

The pricing page lists a free default CPU Studio with 16 GB RAM, requiring a
restart every four hours on the free tier. Starter GPU credits are conditional,
not guaranteed recurring free GPU hours. Verify the actual account offer and
avoid paid machines/credit auto-reload without approval.
[Official pricing](https://lightning.ai/pricing),
[credit eligibility](https://lightning.ai/docs/platform/overview/faq/billing).

A candidate for an x86 Linux simulation preflight after adapting storage/runtime
assumptions. Package-install permissions and deployment remain untested here.

### Oracle Always Free

Current Always Free documentation specifies Ampere A1 capacity equivalent to
**2 OCPUs and 12 GB RAM**, not the older 4/24 figure. Home-region capacity can
be unavailable and idle instances can be reclaimed. Signup requires verification;
only explicitly free-eligible resources within limits should be considered.
[Official limits](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm),
[signup requirements](https://www.oracle.com/cloud/free/).

This is CPU capacity, not free GPUs. ARM/native-library compatibility requires a
preflight. The 1 GB micro shapes are unsuitable for our configured 3 GB heap.
No Oracle deployment was performed.

### Colab Free And Existing Paid Access

Free resources and accelerator types are variable, not guaranteed. Colab advises
using CPU when a GPU is unused. Free managed runtimes restrict distributed workers
and other noninteractive uses; do not create worker farms or bypass quotas/timeouts.
[Official FAQ](https://research.google.com/colaboratory/faq.html).

The existing paid account is still the lowest-friction option: CPU notebooks for
game generation, GPUs only when the trainer/model benefits. Check remaining units
and current account limits before allocating hardware.

## Conditional Programs, Not Permanent Free Pools

**Google Cloud trial:** eligible new customers get $300 for 90 days. GPUs are
restricted until an upgrade to paid billing, which enables chargeable usage.
A temporary CPU VM experiment may help, but no automatic billing upgrade is
appropriate. [Official trial restrictions](https://docs.cloud.google.com/free/docs/free-cloud-features).

**TPU Research Cloud:** approved researchers can get temporary TPU quota, with
research-sharing/feedback requirements. Associated VM and storage services can
still cost money. This needs TPU/XLA engineering and does not help Java simulation;
it is a later application option, not guaranteed immediate capacity.
[Program FAQ](https://sites.research.google/trc/faq/).

## Recommended Order

1. Preserve the original bundles when resuming existing Colab experiments.
2. Check Kaggle's quota/Colab benefit; port training before the full workflow.
3. Try one CPU simulation on Lightning, or Oracle after ARM dependency checks.
4. Measure compilation, JVM startup, simulation, Python decisions, and I/O
   separately. Consider compilation reuse and local scratch storage with durable
   checkpoints before distributing jobs.
5. Introduce isolated engine/database copies per worker and provider-neutral
   storage before parallelism. Never run workers against the shared database.

Known workflow gap: `stage('train')` audits and immediately trains; it does not
pause for human warning review. Avoid Run All. Split audit/export from training
before promising an approval gate. Runtime source was left unchanged here so
existing frozen cloud bundles can still resume.
