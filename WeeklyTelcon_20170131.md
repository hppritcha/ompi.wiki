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

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### Review [Milestones v1.10.6](https://github.com/open-mpi/ompi-release/milestones/v1.10.6)
* 

### Review [Milestones v2.0.2](https://github.com/open-mpi/ompi-release/milestones/v2.0.2)
* Put out RC yesterday.
* ireduce fix - could and should release today.
* No objections, releasing today, assuming MTT looks okay.
* close the door on PRs for v2.0.x for a weekish.

### Review [Milestones v2.1.0](https://github.com/open-mpi/ompi-release/milestones/v2.1.0)
* What's going on with --disable_dlopen failure.  Recent PRs are getting Xed due to an undefined ref with --disable_dlopen on yoohoo cluster.
   * Giles posted on a couple, that it looks like a dirty tree.  Failure is it can't copy bits to m4 directory.
   * Howard see, when it links hello_world it looks like it fails with unsat symbol.
   * Don't see this issue in v2.0
   * The symbol is opal_declspeced
   * Perhaps it's several things going on.
   * PR2885 - PMIx 2885 - red X on disable_dlopen.
   * No one can hit this by hand (jeff and Ralph both tried). GCC 4.85 and 4.81.
* Ralph is working on update to PMIx Master that will have pthread_locking fix.
   * If that's okay, Ralph will add new PR to roll PMIx Master into OMPI 2.1.1 (within a few days)
* Mellanox has some PRs for v2.1.
   * want to resolve issues with CI before we Pull more PRs.
* Estimated Schedule: Middle of March.


### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
*

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
*

### MTT Dev status:
*

---
### Exceptional topics
*

---
### Status Updates:
*

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
