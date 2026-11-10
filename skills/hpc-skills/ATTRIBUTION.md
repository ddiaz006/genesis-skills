# Attribution

**Team:** ModCon Base CAF Team

**Author:** Matt Baughman (PPPL)

**Contributors:** Kyle Felker (ANL)

**Author (`kubernetes`, `nrp`):** ddiaz006 (UC San Diego / SDSC, National Research Platform)

Licensed Apache-2.0 as part of this subtree - see [LICENSE](LICENSE).

Skills included:
- `aurora` — ALCF Aurora (PBS, Intel Ponte Vecchio GPUs, oneAPI/SYCL, DAOS/Lustre flare storage)
- `frontier` — OLCF Frontier (Slurm, AMD MI250X GPUs with ROCm/HIP, Cray programming environment)
- `kubernetes` — Kubernetes batch computing with kubectl on any cluster (Jobs, Indexed Jobs, storage, troubleshooting)
- `nrp` — National Research Platform Nautilus (Kubernetes, NRP usage policies, GPUs, Ceph storage, managed LLMs)
- `pbs` — PBS/OpenPBS batch job scheduling on any PBS cluster
- `perlmutter` — NERSC Perlmutter (Slurm, CPU vs GPU nodes, QOS tiers, NERSC allocations)
- `slurm` — Slurm batch job scheduling on any Slurm cluster

## Sources

The `aurora` skill (revised 2026-10) is derived from the ALCF user guides,
published at https://docs.alcf.anl.gov/aurora/ from
https://github.com/argonne-lcf/user-guides. Most content is paraphrased; a few
short command examples (CPU binding lists, the simplified
`gpu_tile_compact.sh`, DAOS container options, `ZEX_NUMBER_OF_CCS`, proxy
settings) are adapted from those pages. No explicit license was found in the
upstream repository at the time of inclusion. Queue limits, filesystem names,
module versions, and `mpiexec` behavior were also checked directly on Aurora
on 2026-10-21; where the live system and the guides disagreed, the skill
follows the live system and says so.

The `nrp` skill summarizes the public NRP user documentation
(https://nrp.ai/documentation/) and the 7NRP tutorial materials
(https://github.com/nrp-nautilus/7nrp). Gatekeeper constraints, GPU product
labels and storage classes were checked on the live Nautilus cluster on
2026-10-15. The `kubernetes` skill is written from general Kubernetes
documentation and does not copy upstream text.
