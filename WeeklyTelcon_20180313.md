# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees

* Josh Hursey
* Edgar Gabriel
* Todd Kordenbrock
* Jeff Squyres
* Nathan Hjelm
* Geoffroy Vallee
* Howard
* Josh Ladd


## Agenda/New Business

# Minutes
## Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
### Review v2.x [Milestones v2.1.3](https://github.com/open-mpi/ompi/milestone/31)
* ROMIO datatype PR: https://github.com/open-mpi/ompi/pull/4895
  - Edgar to work with RMs to get the ROMIO patches into this RC
  - 3 patches in series
    - Datatype patch from George - higher risk, so merge in after rc once it has undergone more testing
    - ROMIO module fix from Edgar (2.x, 3.0, 3.1) - low risk, merge now
    - Data sieving fix from Edgar (2.x, 3.0, 3.1) - low risk, merge now
* Release 2.1.3rc4 today/tomorrow - short turn around on rc - still plan on releasing this week

### Review v3.0.x [Milestones v3.0.1](https://github.com/open-mpi/ompi/milestone/30)
* MPIR_proctable blocker https://github.com/open-mpi/ompi/pull/4904
  - Add the test to MTT (`ompi-tests/orte`) - test in https://github.com/open-mpi/ompi/issues/4892

### Review v3.1.x [Milestones v3.1.0](https://github.com/open-mpi/ompi/milestone/27)
* MPIR_proctable blocker https://github.com/open-mpi/ompi/pull/4905

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+base%3Amaster)
* 

## [Face-to-Face Meeting](https://github.com/open-mpi/ompi/wiki/Meeting-2018-03)
* Next week is the face to face
  - Teleconf will still happen as normal

## MTT / Jenkins Testing Dev
* Switch your MTT URL's to the S3 bucket. MD5 issue has been resolved now.
  - https://www.mail-archive.com/devel@lists.open-mpi.org/msg20505.html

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

