# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen (IBM)
* Brian
* Geoffroy Vallee
* Todd Kordenbrock
* Thomas Naughton
* Ralph
* Howard Pritchard

## Agenda
* *Please don't post Pull Requests on Friday*

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
* Released on Friday v2.0.4
* Intended to be the last of the v2.0.0 series
* *!!! No one open PRs on v2.0.x anymore unless Jeff or Howard approves!!!*
* Howard can't get to AWS instance anymore.
   * This is new, Brian can't look at it today.

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* Still over the New Year horrizon
   * A couple of PRs need to be reviewed.

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestone/17)
* No progress on v3.0.1,  Hope to have an update next week.
* Please review for PRs

### Review v3.1.x Milestones v3.1](https://github.com/open-mpi/ompi/milestone/27)
* No progress on v3.0.1,  Hope to have an update next week.
* Please review for PRs
* Need to bug Absoft and Amazon for MTT for v3.1

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* Looking across the board, only hugely red spot, is usNIC v3.0 test.  A bunch of failures.

---
## MTT / Jenkins Testing Dev
* Jenkins has gotten sick last few weeks.  Some things need to be cleaned up.
* *Brian taking down AWS Friday*
* *Please don't post Pull Requests on Friday*
* Howard has some ARM boxes to test multi-box OSHMEM
   * CI testing - Howard setup 3 boxes per Brian's java webstart thingy.
   * Probably will run single box OSHMEM.
* IBM will enable OSHMEM + UCX in coming weeks.

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Looking pretty good

### This week Discussion Points.

### Oldest PR
* Patcher Overwrite - [PR 2941](https://github.com/open-mpi/ompi/pull/2941)

### Oldest Issue
* Allinia - Debugger attach on v2.x - [Issue 3660](https://github.com/open-mpi/ompi/issues/3660)
* Request they retest with new version - [Issue 3384](https://github.com/open-mpi/ompi/issues/3384)

### Next face-to-face meeting
* Jan / Feb
* Possible locations: San Jose, Portland, Albuquerque, Dallas
* Discuss What to do for partner's broken CI pieces?
* Big section of going through old issues and old PRs.

---
### Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
