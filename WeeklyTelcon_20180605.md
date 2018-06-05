# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Jeff Squyres
* Geoff Paulsen
* Geoffroy Vallee
* Howard Pritchard
* Thomas Naughton
* Brian
* Nathan Hjelm

---
# not there today (I keep this for easy cut-n-paste for future notes)
* Edgar Gabriel
* Joshua Ladd
* Todd Kordenbrock
* Xin Zhao
* David Bernholdt
* Howard Pritchard
* Matthew Dosanjh
* Dan  Topa (LANL)
* Akvenkatesh
* Ralph 
* Josh Hursey



## Agenda/New Business

# Minutes
## Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
### Review v2.x [Milestones v2.1.4](https://github.com/open-mpi/ompi/milestone/36)
* v2.1.4 - Targeting Oct 15th,
* No complelling reason, but might pull in the date to assist with more testing on v4.0
* lower priority to v3.0 and v3.1
* No new news on v2.1.x

### Review v3.0.x [Milestones v3.0.2](https://github.com/open-mpi/ompi/milestone/34)
* Schedule:
   * Still has not shipped
* Ready to ship v3.0.2
   * Discussed if [Issue2614](https://github.com/open-mpi/ompi/issues/2614) which is marked as critical is a blocker.
      * Geoff Dropped the connection at this point, and new new updates in the minutes after THIS POINT.
   * Brian to try to do the release mechanics ASAP, but may not get to it this week.
   * We *may* want a v3.0.x version of https://github.com/open-mpi/ompi/pull/2630 in v3.0.2.
      * After discussion: yes, we want v3.0.x and v3.1.x versions of this PR.  Master PR filed at https://github.com/open-mpi/ompi/pull/5200.  Jeff Sq will create v3.0.x and v3.1.x PRs when #5200 is merged.

### Review v3.1.x [Milestones v3.1.0](https://github.com/open-mpi/ompi/milestone/27)
* Not much to update here.  PR's chugging through.
* Brian was out for last 4 days, so didn't have much of an update today.

### v4.0.0
* Schedule:  mid-July branch.  mid-Sept relelase.
* Still working through iWARP issues; LANL waiting for Chelsio RNICs.
* No further / substantive update since last week (4 day weekend prevented a bunch of work this past weekend).

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+base%3Amaster)
* Decided to file https://github.com/open-mpi/ompi/pull/5200 to begin the long process of deleting osc/pt2pt (by enabling all relevant RDMA BTLs so that every transport will use osc/rdma).
* Nightly Coverity runs are failing -- Brian to investigate why.

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Mellanox MTT seems to have some config problems right now.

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

