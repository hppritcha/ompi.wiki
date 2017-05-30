# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Edgar Gabriel
* Artem Polyakov
* Jeff Squyres (Cisco)
* Howard
* Josh Hursey
* Joshua Ladd
* Murali (LLNL)
* Todd Kordenbrock
* David Bernholdt
* Nathan Hjelm
* Ralph

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### 1.10.8 - no plans.
* 1.10.x branch is closed, don't bother filing PRs. 

### 2.0.3
* Howard is doing a few more items on the Checklist, with plans to release June 1st.
* Ralph closed some really old Issues that were not updated in a long time.
* This week - There are a lot of issues on v2.0.x milestone.  We'd like to move these to either v2.1.x or v3.x  Do we need to fix them in v2.0.x?  or beyond?
   * EVERYONE please review open v2.0.x Issues.
   * Close them if it's already addressed.
   * Move them if needed.

### Review v2.x
* No update here.  No reason to update, or Schedule for next release.
* Take this offline to talk at face to face: 
   * Issue 3442 - 32bit builds are busted, probably affects v2.1.x also.
   * Could be exotic architecture issue, or possibly just our CMA glue isn't right.  CMA seems to be masking the issue?

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* Ralph created an unofficial RC1 of PMIx 2.0
   * updated master with this.
   * Rolled this into giant orted PR.
* Some discussion last week about Checkpoint restart - 
   * Think we decided that they'd remove take CR 3554 (remove various sub components)
   * We still need a PR to remove CR from v3.x  (leave it in master).
* Brian is in driver seat for RCs on this one.
   * Howard hasn't been able to talk to Brian in 2 weeks.  He will reach out.
* v3.x update to v3.0.x changes didn't happen.
* When we did v2.x we pulled out Checkpoint Restart out of master, and then remove it from v3.x/v3.0.x also.
   * Brian will do this after the rename.
* Schedule for v3.0.0
   * We're behind.
   * Not sure if we're ready for a CR when the runtime isn't ready.
* PMIx update (via Josh as Ralph is out):
   * PMIx team has agreed to release the current state of PMIx master as v2.0, and will release the cross-version support as v2.1 since it doesn't represent a change to the "standard".  There is one more bug fix we want to get into it and then Ralph will roll the release candidate.


### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* 

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Still seeing some 'make check' errors, which is disturbing.
   * Jeff hasn't been able to focus on that.
   * Some kind of compile error, but not seeing the compile error.
      * 32bit, 64bit is fine.
* Should clean up compiler warnings.
* MPI_Send_receive_replace - seems to fail consistently.
* Simply large send, managed CUDA.
* Timeouts are all CUDA related - nvidia.
* Issue: Redhat stock autoconf (rather than build our own)
* Someone added autogen requirement of "correct" 1.15 version.
   * update broke Travis, but Travis always break (bad)
   * website specifies versions of automake / autoconf we require.
      * bug in 1.14, so everyone jumped to 1.15.  (thought 1.12 is reported to work)
   * We should not merge things to master, If PR checker breaks.
   * https://github.com/open-mpi/ompi/pull/3602 - make autoconf track posted requirements.,
   * PMIx requires 1.15 - got dinged that they weren't checking for version of autoconf that website says we require.
      * Came in on Thursday, and started failing when we recurse down there.
   * Came up on mailing list - Do sometimes get people reporting the 1.14 bug, because no requirement check.
   * ACTION - will update PRchecker / CI to use correct version of autogen.


### MTT Dev status:

---
### Exceptional topics
* Spectrum MPI customers asking for help on Open MPI mailing lists.
   * IBM will identify the Spectrum mailing list and send customers there for support issues.
   * Sorry for the confusion.
   * this particular issue boiled down to an installation issue, or an IBM Pami PML specific issue.
   * Community members graciously said not to worry about it, but to please have someone from IBM regularly monitor the mailing lists.
* Face2Face [[Meeting-2017-07]]
   * Date: July 11-13 (9am Tuesday - noon on Thursday.
   * Cisco has booked space in Chicago.
      * Cisco has reserved some space right next to O Hare  (can get shuttle to hotel).  
         * we have met there before.
      * Jeff will come in Monday evening.

---
### Status Updates:

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
