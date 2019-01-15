# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Todd Kordenbrock
* David Bernholdt
* Nathan Hejlm
## Agenda/New Business

# Minutes
## Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
### Review v2.x [Milestones v2.1.3](https://github.com/open-mpi/ompi/milestone/31)
* Relelase v2.1.3 last Friday - Saint Patty's day release.
   * Question about tracking PMIx - Debian can't tie an external PMIx to OMPI very easily, since OMPI v2.0 supports one version, OMPI v3.x supports another version.  Instead of just turning off ABIs, OMPI rejects PMIx if it's the wrong version.
   * Could have OMPI v2.x use just subset of PMIx v2.1 ABI, rather than disabling completely.
   * When they put out a package they have to maintain it for 7 years.  Would like an Open MPI v2.
   * We'll talk more in the face to face.  Issue 4072
* Schedule v2.1.4 - Oct 15th
* Still no evidence for v2.0.x

### Review v3.0.x [Milestones v3.0.1](https://github.com/open-mpi/ompi/milestone/30)
* Posted another RC for v3.0.1 - 
   * Hope this is last.
   * Will not release until we get feedback 
   * Mark (IBM) will test.
   * Like feedback by Thursday.   
### Review v3.1.x [Milestones v3.1.0](https://github.com/open-mpi/ompi/milestone/27)
* Cisco is seeing a number of Spawn issues on v3.1.x in MTT.
   * Jeff will file blocker issue on v3.1.x
   * Like feedback by Thursday.   

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+base%3Amaster)
* Looks low on MTT results, still fighting with MTT download problem.
* OSC compiler failure (gcc v4.1.2) at Absoft - 32bit build.
   * Nathan will look and see.
* Gave up on clean warning build on 32bit builds.

## [Face-to-Face Meeting](https://github.com/open-mpi/ompi/wiki/Meeting-2018-03)
* Going on now.

## MTT / Jenkins Testing Dev
* Every night only half MTT results get through due to MD5Sum issues.
* Josh made PR to comment out MD5sum check.
* Brian has a better approach.

## When should we branch v4.0?
* Better Multithreading (UTK) - what's the scope?
   * In OB1 PML, normal OMP parallel Sections.  Improved for injection and extraction rates.
   * Implications for other PMLs.  Very OB1 specific.  Maybe a little bit in progress.
   * Not doing thread binding.
   * still working on (Half ready)
* ULFM (UTK) own new MPIX functions.  Most is in MPIX, but some in PML.
   * George has test suite they could add to MTT.
   * reday now, no PR yet.
* SPC - Software Performance Counters (looks good)
* Where are we on next MPI Forum?
   * Some hope for an MPI v3.2  Don't wait for this.
* Understand PMIx implications before branch for v4.0
* Decide if we're going to continue to embed hwloc and libevent?
* Moving convo to facetoface.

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

