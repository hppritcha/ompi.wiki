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

### Review [Milestones v2.1.0](https://github.com/open-mpi/ompi/milestones/v2.1.0)
* https://github.com/open-mpi/ompi/issues/3267 - a v2.1.1 based blocker
   * Jeff seems to remember some persistent one sided failure.
   * Looks like issue still opened but PRs PULLed in?
   * Cisco can turn on MTT for master.
* https://github.com/open-mpi/ompi/issues/3268
   * Artem still sees this, but hasn't seen it since Nathan's merge.
* Segfault when trying to launch under a debugger specific to v2.1.1
   * Ralph created a PR with a fix, that should go into a v2.x release.

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* Load Leveler support was removed, but code remains.  IBM approves.
* v3.0 Support items:
   * 64bit 
   * MacOSX10.12
   * FreeBSD
   * Cisco MTT is going -m32 builds.

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* 

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Mellanox is now submitting testing results to community MTT database.  Thanks!
* IBM is working on this.  When Josh tried to add, the entire internal lab networking went down.  Josh!!!
   * Should have this working and submitting results back soon.  Still a few issues to work around.
* Amazon is also working on this.

### MTT Dev status:
*

---
### Exceptional topics
* GIT PR - Why do merge, and not rebase and merge?
   * Shows empty (or sometimes non-empty) merge commits.
   * Idea that we merge exactly what the CI tested.
   * Can be very hard to line up PRs.
   * Good to periodically audit what we're doing, and discuss.
   * the Merge-commit is not signed off (and gets flagged a bunch in CI).
* https://github.com/open-mpi/ompi/pull/3288 
   * Ralph noticed that there was a bunch of OMPI_ env vars that were being propagated, but shouldn't be.
   * ALL OMPI_* was being propagated, but we really should be propagating OMPI_MCA_*.
      * We do set some OMPI_UNIVERSE_SIZE type env vars.
      * Surprised.  It was forwarding env vars that it shouldn't have been.
      * Document that users should stop doing this.
   * We'll continue to discuss next week.
   * There are times when you need to capture something prior to calling OPAL_Init, so influencing STDOUT.
      * These can't be MCA params, because that won't be open yet.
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
