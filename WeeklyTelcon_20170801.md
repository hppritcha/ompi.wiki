# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres (Cisco)
* Howard Pritchard
* Josh Hursey
* David Bernholdt (ORNL)
* Edgar Gabriel
* Geoffroy Vallee (ORNL)
* Ralph
* Artem

---
## Agenda
* Ralph won't be on the call today, but asked if we could discuss [HWLOC 2.0.0a PR 3951](https://github.com/open-mpi/ompi/pull/3951)


### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### 2.0.3
* Targeting next 2.0.x October.

### Review v2.x
* Targeting next 2.1.x mid-August.
* At the moment all v2.1 PRs are failing due to [Issue 3890](https://github.com/open-mpi/ompi/issues/3890)
   * Going to try a run without MxM built in and see if still have issue.
   * Howard can't reproduce.
* Issue looks related to v2.x: [Issue 3685](https://github.com/open-mpi/ompi/issues/3685)
   * no one has looked at yet.


### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* Want to get [PR3863](https://github.com/open-mpi/ompi/pull/3863)
* Get PRs into v3.0.0 in today, and create RC2 tomorrow.
* Amazon is showing failure of SLURM PMI1 support (SLURMs default)
   * easier to see on master.
   * Howard can fix, need to PR to v3.0.0
* Testing on v3.0.0
   * a bunch of errors, but possibly just because SLURM + PMI1 doesn't support Comm_accept.
* PMI1 or PMI2 keys aren't automatically exchanged.
* v3.0.0 Schedule?
   * Howard wants to create an RC2 tomorrow.
       * No reason not to put an RC2 out even though not fully automated, and bug count to 0.
   * Brian Jeff and Howard will discuss Monday.
   * If we really want it completely automated for v3.0.0 release, it's up to Brian's schedule.

## Next branch (v3.1?)
   * Branch for next release will be End of Face to Face in July.

## Master
   * Ralph working on hwloc upgrade. maybe next week.


### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Howard is trying to figure out something with popen, which is why there's a lot of failures in that area.


### MTT Dev status:
*

---
### Exceptional topics
* SPI - no news is good news.
* We'll wait for Jeff S. to put out new auditing google doc.


---
### Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
