# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Edgar Gabriel
* Artem Polyakov
* Jeff Squyres (Cisco)
* Howard Pritchard
* Josh Hursey
* Joshua Ladd
* Mohan
* Todd Kordenbrock
* David Bernholdt
* Nathan Hjelm
* Ralph
* Brian Barrett (Amazon)
* Geoffroy Vallee
* Mark Allen (IBM)
* Sylvain Jeaugey
* Thomas Naughton

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* Discuss [Progression Issue 3616](https://github.com/open-mpi/ompi/issues/3616)
   * openib progression issue.
   * Nathan will try to look at this, this week.
   * Not sure where we might block in the callbacks.
   * George is re-working progression model, but because we're getting new model, we just need an ugly solution for now.
   * Hit this in a non-contiguous one-sided put down in openib via osc_rdma.  The accumulate wants to trigger another callback.  And then a barrier to get the timing right.
   * Nathan thinks he can make the unlock non-blocking in the accumulate lock.


### 2.0.3
* released June 1st.
* No driver for a v2.0.4 at this time.

### Review v2.x
* v2.1.1 went out in May
* No Driver for v2.1.2 at this time.

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* Planning to do v3.0 RC today, but lots of failures in nightly MTTs.
   * Cisco killed a bunch, and will re-kick-off a bunch.
* Datatype and Info Key type errors out of IBM tests.
* Amazon false positives because they're direct launching, but don't support dynamic processes in direct launch.
* Howard sent out request for NEWs updates.
* One additional PMIx issue.
   * orte, opal and PMIx, threading issue from IBM.
   * Some confusion if we have assembly backwards in PMIx 2.0 (Nathan or George)
   * Nathan can take a look when he gets into office today.
   * only seen evidence in PMIx.
   * Issue is in PMIx: https://github.com/pmix/pmix/issues/347
* Ralph sync up with Brian and Howard end of day to hear status of issue, for v3.0 RC.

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
   * ACTION - Brian will update PRchecker / CI to use correct version of autogen.


### MTT Dev status:

---
### Exceptional topics
* Face2Face [[Meeting-2017-07]]
   * Date: July 11-13 (9am Tuesday - noon on Thursday.
   * Cisco has booked space in Chicago.
      * Cisco has reserved some space right next to O Hare  (can get shuttle to hotel).  
         * we have met there before.
      * Jeff will come in Monday evening.
* Ralph's goal is to get all PMIx runtime bugs into v3.0, make it as clean as possible.
   * Scalability?  All the scaling fixing in there, exception of 3 mappers, that could be updated if someone wanted to (to improve scalability with new PMIx 2.0 way of doing things):
      * Non-updated (anyone interested?): sequential mapper, rankfile, and min-dist mappers

---
### Status Updates:

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
