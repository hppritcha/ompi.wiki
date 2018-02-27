# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Josh Hursey
* Edgar Gabriel
* Ralph
* Brian
* Jeff Squyres
* Mohan
* Josh Ladd


* David Bernholdt
* Geoffroy Vallee
* George
* Artem
* Matthew Dosanjh (Sandia)
* Nathan Hjelm
* Todd Kordenbrock
* Thomas Naughton
* Howard
* Edgar Gabriel
* akvenkatesh

## Agenda/New Business

# Minutes
## Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
### Review v2.x [Milestones v2.1.3](https://github.com/open-mpi/ompi/milestone/31)
* v2.1.3rc2 is available - https://www.open-mpi.org/software/ompi/v2.1/

### Review v3.0.x [Milestones v3.0.1](https://github.com/open-mpi/ompi/milestone/30)
* v3.0.1rc3 is available - https://www.open-mpi.org/software/ompi/v3.0/
  - Ship on Friday, unless a blocker appears.
  - Will start the v3.0.2 immediate at that point.
* PMI detection configure: https://github.com/open-mpi/ompi/pull/4861
  - If rc3 goes well, then we will push this to v3.0.2.

### Review v3.1.x [Milestones v3.1.0](https://github.com/open-mpi/ompi/milestone/27)
* v3.1.0rc2 is available - https://www.open-mpi.org/software/ompi/v3.1/

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+base%3Amaster)
* [PR 4854](https://github.com/open-mpi/ompi/pull/4854): ORTE update to PMIx v3 PR for review
  - Good to merge after discussing the functionality being added.
* [Issue 4795](https://github.com/open-mpi/ompi/issues/4795) OB1 out-of-order issue on master
  - [PR 4852](https://github.com/open-mpi/ompi/pull/4852) Did not address the issue.
  - Needs more work
* [PR 2025](https://github.com/open-mpi/ompi/issues/2025#issuecomment-367449434) New activity with a reproducer.
  - Multiple threads calling `MPI_Comm_dup` can cause a hang
  - nextcid needs to progress, but it is blocking... May be worse than that - since it requires re-tooling an older algorithm design.
  - We need to discuss this more in the face-to-face.

## [Face-to-Face Meeting](https://github.com/open-mpi/ompi/wiki/Meeting-2018-03)
* Ralph to present on PMIx-based debugger support (eventual replacement for MPIR)
* CID allocation algorithm per [PR 2025](https://github.com/open-mpi/ompi/issues/2025)
* 

## MTT / Jenkins Testing Dev

* Update your MTT INI files to reflect new URLs (see email)
```
It should just be updating lines like:
  ompi_snapshot_url = https://www.open-mpi.org/nightly/master
to read:
  ompi_snapshot_url = https://download.open-mpi.org/nightly/open-mpi/master
follows the pattern:
 https://download.open-mpi.org/nightly/open-mpi/<release branch>/<tarball name>
```
* Do this before the Face-to-Face meeting (March 18th)

### Review [Master MTT testing](https://mtt.open-mpi.org/)
*

### Oldest PR
*

### Oldest Issue
*

---
## Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2018 [[WeeklyTelcon-2018]]

