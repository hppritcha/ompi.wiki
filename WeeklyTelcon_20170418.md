# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Artem Polyakov
* David Bernholdt
* Edgar
* George
* Howard
* Joshua Ladd
* Nathan Hjelm
* Ralph
* Sylvain Jeaugey
* Todd Kordenbrock

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### Review [Milestones v2.1.1](https://github.com/open-mpi/ompi/milestones/v2.1.1)
* Looking to build v2.1.1 by End of Business next Tuesday.
* Something went into v2.1.1 it's weird if it's not in v3.0
   * 
* Jeff or Howard will email devel.
* PR3334 - everythings fine with dynamic linking, but static linking and SLURM or other PMIx.
* https://github.com/open-mpi/ompi/issues/3268
   * Artem still sees this, but hasn't seen it since Nathan's merge.
   * Marked as blocker for v2.x.
* Mellanox has one more bugfix in HCOLL component - in today.
* Segfault when trying to launch under a debugger specific to v2.1.1
   * Ralph created a PR with a fix, that should go into a v2.x release. PR3323
   * Made this a blocker to get into v2.1.1
* Won't do a v2.0.3 until later in May.

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* Seems like no one is doing v3.0 testing or reporting back to MTT.
   * Only v3.0 results are being submitted by LLNL only on Cray.
* Discussion about lack of focus on v3.0 branch.
* What are folks impressions?
   * IBM want's v3.0 this summer (as currently planned)
   * Discussion that time based releases require sticking with schedule.
   * MUST have folks start contributing MTT testing. 
* Bad spike yesterday, new tests added, and need to wait for PRs for them to resolve.
* PMIx v2.0 is off track, and may not be able to hit.
   * Last major piece needed (and needed ASAP) is the PMIx backwards compatibility.
* Comm create quite slow, decision was to NOT bring in v3.0.
   * Release managers will get on phone and make a decision about this, and then roll a v2.1.1.
* v3.0 Support items:
   * 64bit 
   * MacOSX10.12
   * FreeBSD
   * Cisco MTT is going -m32 builds.
* Ralph is trying to track all of these RTE changes.  "How do we want to do this?"
   * If we break them up, then we might run into problems that things might be problematic.
      * Do you want to break them UP?  More risky and more work, but bigger commit.
* Jeff just found some PRs that weren't PRed to v3.0.
   * He had a to-do, from Master, but not sure if it went to other branches.
   * Nathan saw Jeff's PR, and pointed him at open PR (waiting on Jeff's review)
   * Neither apply to v2.0 or v2.x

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
* MPI_Comm_create performance issue - Issue #3368  (still working on PR)
   * Investigating performance issues with Amber (dynamic application).  One of the things that is obvious is OMPI overhead for MPI_Comm_create is really high, but almost none for MPICH or Intel MPI.
   * He's created a test case that creates a small test case (3 ranks per).  When running this reproducer, he sees 100 times slower than Intel MPI, and MPICH.   The algorithm we're using, it takes multiple steps to converge on Communicator IDs.
   * Artem has a proposed solution to fix this.
   * If you always derive from MPI_Comm_World (is the case in Amber), every communicator will have a unique number in Comm World, but it really just needs to be unique for processes in this communicator.
   * The fix allows 
   * there was a different proposal in the Issue.  George has an unpublished paper, where they carefully studied.
   * Ralph was proposing using a centralized version of this.
   * Concern that this might help ONE application, but don't really understand what this might do for other applications.
      * Proposed fix - Artem doesn't see any drawbacks on this.
      * Didn't use this optimization earlier, but it's a good optimization.
   * We do have a Group collective for Comm_create_group that could in theory do this.
   * How is test coverage for Comm_create ?
      * Not very good, but we have loop_spawn.  But it doesn't hit the corner case that we're talking about here.
   * We had another algorithm that was very fast, that didn't require any communication, but we ran out of space.
      * I think we're using 16bits.  Could we go to 32 bits or 64bits?  Not for all interconnects, like PSM.
      * Had a block CID algorithm, but it required allocating certain CID.
      * Helps for both Comm_dup and Comm_create.
      * Comm_Group create was the problem because not everyone participates.
   * George will look at header in OMPI, and see if we could bump it up 2 bytes.  We still have space to grow.
   * Decision - Everyone likes this patch solution for now, and look at something more complete for longer term.
      * We're calling this as a performance bug, and getting this into v3.0, and v2.1, and v2.0  (not for 1.x).
      * Howard and Brian will talk next week to get Brian's opinion.

* Face2Face -
   * As of right now Coppell only has two weeks available: June 27-29 and July 4-6
   * 

* GIT PR - Why do merge, and not rebase and merge?
   * Shows empty (or sometimes non-empty) merge commits.
   * Idea that we merge exactly what the CI tested.
   * Can be very hard to line up PRs.
   * Good to periodically audit what we're doing, and discuss.
   * the Merge-commit is not signed off (and gets flagged a bunch in CI).
   * Discuss at Face2Face.
* https://github.com/open-mpi/ompi/pull/3288 
   * Ralph noticed that there was a bunch of OMPI_ env vars that were being propagated, but shouldn't be.
   * ALL OMPI_* was being propagated, but we really should be propagating OMPI_MCA_*.
      * We do set some OMPI_UNIVERSE_SIZE type env vars.
      * Surprised.  It was forwarding env vars that it shouldn't have been.
      * Document that users should stop doing this.
   * We'll continue to discuss next week.
   * There are times when you need to capture something prior to calling OPAL_Init, so influencing STDOUT.
      * These can't be MCA params, because that won't be open yet.
   * Face2Face - Some nueances
      * We don't pickup OPAL and ORTE env vars.  Should we forward those?
* Ralph has an issue when using -btl sm.
   * Could put an abort when can't find an endpoint.  But this in BML R2.  Error message coming from there.
   * Portion of code in end_procs - abort will give a stack trace, and can figure out there.
   * this communication is removing advantage of not-doing full modex.  But then doing on-demand modex because they're trying to see who they can talk to.
      * Shouldn't be happening, Ralph will look into R2, and try to figure out who's communicating and why.
   * Ralph will give a presentation next time.  Looks really good, minus a Kernel issue with KNL.
* FYI - You will see lots of Jenkins jobs, that's Brian's adding stuff. jenkins.open-mpi.org - will see lots of builder things.  Amazon fiddling with Jenkin's settings.
* Artem sent out a question 2
   * When you have two app contexts on a line, we map the first one, then the next one starts on the node where the last one finished.
   * Not what was expecting.  Reason for this, was to deal with Comm Spawn, when you start up another context, did have them separated at that time, there was squawking that they needed to overlap.
   * Without comm-spawn, what do we do about debugger daemons.
   * rare to see multiple app-contexts.
   * No discussion / decision.  May be one of those cases where everyone wants it their way, and can't get it right for everyone without more info.

---
### Status Updates:
*

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
