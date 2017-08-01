# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen (IBM)
* Jeff Squyres (Cisco)
* Brian Barrett (Amazon)
* Edgar Gabriel (UofH)
* Josh Hursey (IBM)
* Ralph
* Joshua Ladd (Mellanox)
* Artem (Mellanox)
* Thomas Naughton
* Todd Kordenbrock

---
## Agenda

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### 2.0.3
* Targeting next 2.0.x October.
* Something on nVidia cluster broke, lots of tests failed.

### Review v2.x
* Want to do a 2.1 RC by end of this week.
* A whole pile of open PRs on v2.1 series.  Need to go through these as well.
   * Jeff will review these.
* Issue looks related to v2.x: [Issue 3685](https://github.com/open-mpi/ompi/issues/3685)
   * Jeff added a target and milestone to give this visibility.
   * Discussion.  Could be related to open MPI's memory patcher.

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* Released v3.0.0 RC2 on Friday.
* XLC v12 is giving a lot of issues.
   * IBM will comment by Friday if we can cut support for v12.
* [Propagating PMIx components directory path - Issue3980](https://github.com/open-mpi/ompi/issues/3980)
   * Blocker for v3.0.0
* v3.0.0 Schedule?
   * Need to work on v3.0 bugs!

## Master
* Ralph won't be on the call today, but asked if we could discuss [internal HWLOC 2.0.0a PR 3951](https://github.com/open-mpi/ompi/pull/3951)
   * Cisco did some sanity checking, They all seem to be working properly.
   * Don't know if external component can handle the new hwloc 2.0.0a
      * Some minor breaks from hwloc 1.x to 2.0.  Don't know if this PR handles the external.
   * If this PR doesn't update the external component, then we'd file a blocker issue to allow external to support hwloc 2.0.0.
* [dlopen RTLD_LOCAL for python bindings](https://github.com/open-mpi/ompi/issues/3705)
   * Other's please test platforms and update platforms.

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Howard is trying to figure out something with popen, which is why there's a lot of failures in that area.


### MTT Dev status:
*

---
### Exceptional topics
* SPI - no news is good news.
* Jeff S. to put out new auditing google sheet.  He will send out "soon".
* Briant updated release page.


---
### Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
