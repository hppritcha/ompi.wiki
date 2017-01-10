# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Artem Polyakov
* Brian Barrett
* George
* Howard
* josh Hursey
* Josh Ladd
* Ralph
* Ryan Grant (SNL)
* Todd Kordenbrock
* Nathan

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### Review [Milestones v1.10.6](https://github.com/open-mpi/ompi-release/milestones/v1.10.6)
* Ralph put in the approved stuff this morning.
* Still 7 PRs that need review.
* No schedule yet.
* Want to check that 2678 doesn't impact 1.10, but think it might.
* 1.10.6 has an issue with patcher, but thoughts are not to drive a 1.10.6.
* 

### Review [Milestones v2.0.2](https://github.com/open-mpi/ompi-release/milestones/v2.0.2)
* Will need another RC to fix issue 2678/2679 (master) not merged yet.
   * AMD save/restore all bits of register.  Only happens with -fPIC and -O(2? or 3?)
   * will merge 2.0.2 of this after CI finishes.
* Building for Ubuntu, had to set built in atomics for ppc64 to get FIFO to work.
   * Issue 2677 - But when we try atomics for ppc64 with -m32, make distcheck find another issue.
      * on ppc use a much faster algo.  Nathan will look at.
   * Think we dealt with on Master, but may not have brought over.
      * Nathan added a check to see if 64bit was there.  Saw similar on Intel 32bit virtual machine.
   

### Review [Milestones v2.1.0](https://github.com/open-mpi/ompi-release/milestones/v2.1.0)
*

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
*

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
*

### MTT Dev status:
*

---
### Exceptional topics
* Progress thread in v2.0.x - always off?  Should we remove all code that references it?  Do we need configury to enable?  something else?


---
### Status Updates:
*

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
