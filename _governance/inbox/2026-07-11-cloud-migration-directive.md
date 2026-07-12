# Capture: full cloud migration directive (owner, 2026-07-11)

Verbatim:
> "all the projects were originally created, run, edited all on my mac,
> locally. They are all still here, some archived, mostly active. There has
> been no full migration to the cloud yet. I do want migration to be
> completed, but it needs to be done carefully, with confirmation of steps
> as we go."

Implications (NOT directive until intake): Mac JB-1272 = canonical origin of
all projects. GitHub = partial mirrors (code only; big binaries excluded by
gitignore: Lens scenes ~156MB, datasets ~1GB, ml-models ~794MB,
unity-data-collector ~8.4GB, plus archived projects never pushed). Migration
target state: cloud = source of truth (git for code, object storage for
binaries/assets), Mac = working client. Method: stepwise with owner
confirmation per step. Ties to assets.csv single-copy risks and the
B2/R2 object-storage recommendation in the infrastructure discussion.
