# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees

* Geoff Paulsen (IBM)
* Jeff Squyres
* Brian
* Geoffroy Vallee
* George
* Howard
* Josh Hursey
* Mathew / SNL
* Mohan
* Nathan Hjelm
* Ralph
* Todd Kordenbrock
* Edgar Gabriel


## Agenda

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
* NEWS - Labor intensive to make NEWs every time.  Can't we automate this?
*    Can we just use the short titles from the PR titles?
*  Not this week.
* Don't include high sierra fix.
* Schedule: Get it out this week.

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* v2.1.3 (unscheduled, but probably jan 19, 2018)
   * PR4172 - a mix between feature / bugfix.
* Are we going to do anything for v2.x for hwloc 2?
   * At least put in a configure error if detects hwloc v2.x

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestone/17)
* v3.0.1 
   * Still targeting End of October for release of v3.0.1
   * a few PRs need review.
   * Schedule: Still shooting for End of October.

### Review v3.1.x Milestones v3.1](https://github.com/open-mpi/ompi/milestone/27)
* v3.1.x -
   * Roll hwloc back to 1.11.7 on v3.1.x branch (Ralph put together, Brian reviews)
   * Will support an external hwloc v2.0.x, but default will be hwloc 1.11.7.
   * PMIx - v3.1.0 was supposed to go out with PMIx 2.1.0 with cross version support
      * Cross version support of PMIx is working fine, as long as not using PMIx shared memory.
         * Fixing shared memory piece in v2.1 (with cross version support) needs a complete re-write.
      * Ticket out there, needs review,
      * Do we want to ship with PMIx v2.0 an no cross-memory support?  Or PMIx v2.1, but don't support shared memory?  (would have a number of build time flags to throw to get this to build).
   * Could delay...
   * Could we ship BOTH, and have the default be the PMIx v2.0 with shared memory.


      * This would leave the hwloc 2.0 enhancements in OMPI, but back down the hwloc version to v1.11.7
   * Making a new component in v3.1 and backing down version to v1.11.7 - Brian will own (thanks)
* Schedule - still do a v3.1 drop before super computing.
* v3.1.x Snapshots are not getting posted.
   * Has to do with cron failures - went to ompi_team.  cron on gater.  Nightly cronjob sync.py.
      * Ralph is forwarding to Brian.
   * Causing nightly mtts to not be run.
   * Brian didn't get cron failure emails.
* Add v3.1 to MTT tests
   * Database is active now to accept v3.1 tests.
* Last week MTT disk filled up.
* PMIx 2.1 should get in in time for v3.1
   * In master, but no PR to OMPI v3.1.x yet, since they haven't released it yet.
   * Still intending to whip OMPI v3.1.0 with PMIx 2.1, but backup plan is PMIx v2.0 (there now)

* Administration
   * Revised Bylaws - 
      * rewording "group" and "community" to be more explicit to reflect involvement level of developers or contributors in other ways (like providing resources, etc).
      * Helps support those who support us.
      * voting yet via reply in email is sufficient.
* After Bylaws pass, will Nominate for formal membership

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)

---
## MTT / Jenkins Testing Dev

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
