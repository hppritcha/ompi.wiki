# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees

* Josh Hursey
* Edgar Gabriel
* Brian
* Howard
* Thomas Naughton
* Todd Kordenbrock
* Artem Polyakov
* Geoffroy Valle
* Jeff Squyres

## Agenda/New Business

# Minutes
## Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
### Review v2.x [Milestones v2.1.3](https://github.com/open-mpi/ompi/milestone/31)
* 2.1.3 release early this week
* Slip to next release
  - [PR 4876](https://github.com/open-mpi/ompi/pull/4876) to next release
  - [PR 4879](https://github.com/open-mpi/ompi/pull/4879)
* HDF5 issue outstanding (UTK and UH investigating)

### Review v3.0.x [Milestones v3.0.1](https://github.com/open-mpi/ompi/milestone/30)
* No blockers

### Review v3.1.x [Milestones v3.1.0](https://github.com/open-mpi/ompi/milestone/27)
* Ready to generate a new RC

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+base%3Amaster)
* Artem investigating some PMIx problems (may be UCX related, but may impact others). Will continue to investigate and post an issue when he has more details.
* 

## [Face-to-Face Meeting](https://github.com/open-mpi/ompi/wiki/Meeting-2018-03)
* 

## MTT / Jenkins Testing Dev
* MTT relies on MD5 being updated, but new S3 bucket doesn't currently generate this file.
  - Brian is investigating a fix
* May add NAG compiler to CI testing

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Some sites have not been reporting (IBM, Cisco) - might be MD5 related.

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

