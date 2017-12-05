# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Edgar Gabriel
* Geoffroy Vallee
* Howard Pritchard
* Joshua Ladd
* Joshua Hursey
* Ralph
* Todd Kordenbrock
* Thomas Naughton

## Agenda
*

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
*

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* 

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestone/17)
* 4509 - Jeff and Howard will discuss. 

### Review v3.1.x [Milestones v3.1](https://github.com/open-mpi/ompi/milestone/27)
* v3.1.0 still has Blocker [Issue 4509](https://github.com/open-mpi/ompi/issues/3660)
* Are we going to try to stick with date based release?
* v3.1.x is STILL having a problem with building with Portals.
   * Need some fix for v3.1.x.  Simple fix is [PR 4521](https://github.com/open-mpi/ompi/pull/4521)
   * Longer Term refactoring solution is [PR 4527](https://github.com/open-mpi/ompi/pull/4527)
   * Which should we do for v3.1.x?  Both are acceptable for v3.1.x (Todd Kordenbrock)

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* GATHER is getting wrong answer on master.  in 
* OSC TCP - abort segfaults
* Jenkins has been a bit flaky also.  
   * In configury FC not able to generate code
   * In configury Not able to dlopen something.

---
## MTT / Jenkins Testing Dev
* Seems to be a memory leak in the OMPI Jenkins
  - Working on a solution
  - Workaround by turnning off pipeline builds.

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* 

---
* 

---
## This week Discussion Points.

### Oldest PR
*

### Oldest Issue
* 

### Next face-to-face meeting
* See on list email
  - Tentatively: Jan 23-25
  - Geoff will send email to devel-core asking if the community wants to push the date back to Feb or March.

---
## Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
