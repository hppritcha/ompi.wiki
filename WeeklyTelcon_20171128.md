# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Josh Hursey
* Jeff Squyres
* Geoffroy Vallee
* Howard Pritchard
* Ralph
* George
* Todd Kordenbrock

## Agenda
*

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
* 

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* 

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestone/17)
* 

### Review v3.1.x [Milestones v3.1](https://github.com/open-mpi/ompi/milestone/27)
* Target v3.1.0 before the new year. Target about 2 weeks from now
* OSC Monitoring code [PR 4527](https://github.com/open-mpi/ompi/pull/4527) to master
  - Need feedback from the community on the structure change
  - Need this in v3.1.0 or some version (e.g., [PR 4521](https://github.com/open-mpi/ompi/pull/4521)) for Portals support (otherwise it will be broken)
  - George to send email to list asking for comment

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* [PR 4532](https://github.com/open-mpi/ompi/pull/4532) local spawn
  - Parallelize the local spawn
  - Harvest threads at the end of the launch
  - If nothing specified then start number of threads equal to the number of cores
    - Suggested stating threads based upon PPN at launch time
    - Suggested forking then forking to minimize page table copy overhead/serialization
  - Target Post 3.1 release
  - Josh to send out some of the thread launch scaling data taken from a Power8 system with PPN up to 160
* LSF/CSM - [PR 4439](https://github.com/open-mpi/ompi/pull/4439)
  - IBM to review

---
## MTT / Jenkins Testing Dev
* Seems to be a memory leak in the OMPI Jenkins

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* 

---
## This week Discussion Points.

### Oldest PR
* 

### Oldest Issue
* 

### Next face-to-face meeting
* See on list email

* Possible locations: San Jose, Portland, Albuquerque, Dallas
* Discuss What to do for partner's broken CI pieces?
* Big section of going through old issues and old PRs.

---
## Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
