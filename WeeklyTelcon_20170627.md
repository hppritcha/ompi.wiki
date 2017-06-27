# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres (Cisco)
* Howard Pritchard
* Josh Hursey
* Todd Kordenbrock
* David Bernholdt (ORNL)
* Nathan Hjelm
* Ralph
* Brian Barrett (Amazon)
* Artem

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### 2.0.3
* Targeting next 2.0.x October.

### Review v2.x
* Targeting next 2.1.x mid-August.

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* No RC last week.
* Going to merge in last couple of Ralph's PMIx changes.
* Josh Hursey needs to review [PR 3754](https://github.com/open-mpi/ompi/pull/3754).
* Will create an Open MPI v3.0.0 RC1 today.
* Focus of RC1 testing will be around Orte launching.  
   * Some orteds are still getting killed sometimes.
   * Some complaints in killing changes 
* Larger picture schedule for v3.0?
   * Like to get feedback on RC1.
   * Haven't had a lot of testing on v3.0 branch now.
* There are a bunch of MPI layer PRs  (some are review required)
   * two PRs
   * ROMIO PR (requires REVIEW)
   * RDMA PR (requires REVIEW)
   * Any special features for NEWS?  Only responses from Mellanox.
* MTT Cisco turned off Leave Session Attached is busted.
* IBM added some MPI dependencies in OPAL layer, but no CI caught it.
   * autogen.pl -nompi and some other flag, would catch some abstraction layer violations like this.
* Branch for next release will be End of Face to Face in July.
* Expectations for Folks to test RC.
   * Down the road we should make a release tarball each night, and have MTT test THAT nightly.
   * Very different in how they're built, until they call 'make dist'.

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* Some corruption in Cray PMIX component on Master, about a week ago.
* Monitoring components - replaces ptraces stuff.  Some segv in this.
   * Don't think they're supposed to be on by default.  Possibly bug in GLUE.


---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Mellanox was having some MTT testing issue, Artem will look at it.
   * Mellanox might be seeing it because of deprecated build status stuff.
* Some issues with tests running successfully, but then hangs at the end of output, and dies due to Timeout.
* Right Now PRs, building exactly what the person PRs,
   * But could build AFTER a merge of the PR and test THAT.
   * IBM has seen internally this method has caught a failure before it was merged to the branch.
   * Amazon likes this approach also.
* Have always allowed merging to Master without a PR, but trying to make it more attracted to PR.
* Still test each commit to master, and also 
* ompi_scripts/Jenkins - all available, can make changes there.

### MTT Dev status:
* Intel is pushing content somewhat regularly, but unclear how much longer.
   * Not seeing much benefit.
* Howard - Trying to use it an trying to work on viewer.

---
### Exceptional topics
* Face2Face [[Meeting-2017-07]]
   * Date: July 11-13 (9am Tuesday - noon on Thursday.
   * Cisco has booked space in Chicago.
   * Jeff will see about setting up a Web-Ex for those who are interested.
      * Please email him if you are interested in attending via Web-Ex.

---
### Status Updates:
* Cisco - Focused on release manager things.
* ORNL - IBM helping with some cluster issue.

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
