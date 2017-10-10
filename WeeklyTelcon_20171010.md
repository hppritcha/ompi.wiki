# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees

* Geoff Paulsen (IBM)
* Jeff Squyres
* Edgar Gabriel
* Howard
* Josh Hursey
* Joshua Ladd
* George
* Mohan
* Nathan Hjelm
* Ralph
* Thomas Naughton
* Todd Kordenbrock

## Agenda

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
* Iterating a bit on disabling cuda inside of hwloc 4249 PR on this branch.
   * Issue 4248 - disabling cuda on hwloc
   * On all existing release branches, do -cuda=no for hwloc configury.
* Issue 2525 - may close since users can't access.

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* v2.1.3 (unscheduled, but probably jan 19, 2018)
   * PR4172 - a mix between feature / bugfix.
* nothing happening much now.  Some outstanding
   * 4229 -  Geoff Review.
* Are we going to do anything for v2.x for hwloc 2?
   * At least put in a configure error if detects hwloc v2.x

* HWLoc is about to release v2.0
   * If topology info comes in from outside, what hwloc was that resource manager using?
   * Is the XML annotated with which version of hwloc generated it?
   * would be nice to gracefully fail, since fairly opaque.
   * Seems like we'll need a rosetta stone for
   * HWLOC is a static framework.
   * Brice is going to get HWLOC by super computing, but it might be tight.
   * Are we comfortable releasing with an alpha/beta version of HWLOC imbedded.
   * OMPI 2.x will not work with HWLOC 2.0, because Changed APIs.
      * May want some configure errors (not in there yet)
   * 3.0 only works with older hwloc pre-2.0.  In v3.0.x if it's hwloc 2.0, we error at configure.
   * in 3.1 branch external hwloc allows either hwloc 2.0 or older hwloc, but must decide at build time.
   * Still have to run 3.1 everywhere.
   * Do we want to backport the hwloc 2.0 support to v3.0?

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestone/17)
* v3.0.1 - Opened the branch for bugfixes Sep 18th.
   * Still targeting End of October for release of v3.0.1
   * Everything ready to push has been.


### Review v3.1.x Milestones v3.1](https://github.com/open-mpi/ompi/milestone/27)
* Branched v3.1 last night, but forgot to build nightly tarballs.  
   * Building now.
   * Still getting a ton of TCP errors.
      * Mohan and George going back on forth for a solution.
      * Both master PR 4263
* Want to *create first RC* soon, but need this PR 4263 in first.
* PMIx 2.1 should get in in time for v3.1
   * On Thursday will talk about this.
   * At Euro MPI - folks talked about.  A lesser used PMIx feature to help support Sessions.
   * Minus this change
   * One new feature is cross version compatibility.
   
   * PMIx version 2.x will support one step back, PMIx v1.x  Not sure if it support v1.0 and v1.1 and v1.2
   * Discuss next week exactly what this supports.
   * useful for slurm build with older PMIx.

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* Minus TCP btl things, looking good.
* A lot of hangs going on too, but can't debug until TCP is fixed.
* proc_hostname code not coded correctly for 3 years.  git bisect from PMIx from 2 weeks ago
   * Giles posted a fix
   * IN.

---
## MTT / Jenkins Testing Dev
* Python client doesn't have nightly snapshot integration.
   * Need this since this is most of the release testing.

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* 

### This week Discussion Points.
* Website - openmpi.org
   * Brian trying to make things more automated, so can checkout repo, etc.  Repo is TOO large.
   * Majority of the problem is the Tarballs.  and already storing those in S3.

### Oldest PR

### Oldest Issue
* [Need to see if Attributes are MT](https://github.com/open-mpi/ompi/issues/4) - IBM will see if we have any tests to audit.
   * Asked, need to get answer back from them.

### Next face-to-face meeting
   * Jan / Feb
   * Possible locations: San Jose, Portland, Albuquerque, Dallas

---
### Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
