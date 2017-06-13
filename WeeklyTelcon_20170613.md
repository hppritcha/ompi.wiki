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
* George
* Ryan Grant

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 


### 2.0.3
* released June 1st.
* No driver for a v2.0.4 at this time.

### Review v2.x
* v2.1.1 went out in May
* No Driver for v2.1.2 at this time.

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* PMIx - Looking good.  Need Josh Hursey to confirm the threading issue is resolved.
   * Ralph finished a branch that Josh can build (just now),  Josh will kick off build and test today.
* Cisco tests had lots of issues (everything hung, some issue with slurm on cluster).
   * Yesterday switched it over to rsh instead.  Maybe not enabling prefix by default.  Not getting LD_LIBRARY_PATH propagation by default.
   * libquadmath, and libimf issues.
   * Has so many things that he preloads on launching node before he launches, so rsh is problematic for that.
   * Cisco is using little older SLURM 14.03.  (just after 2.6 after numbering scheme change).
* We were Planning to do a v3.0 RC last week, but that didn't happen.
* We'll wait on an RC for two things:
   * Cisco MTT is a bit concerning.  Doing an srun under the covers, it just hangs on all Master, 3.0, 2.0.
      * Sporadic hangs (may be fixed now, but it's sporadic), and failures on ppc64le chips.
      * sbatch, and mpirun.
      * both manually runs fine.
      * Similar issue at UT - crank up the logging of SLURMD or run in foreground.
      * Tripple check that it's not picking up daemons on the node.
      * Amazon is running under SLURM 16.? - though currently direct launching.
      * LLNL "gadget" is running okay.
   * Ralphs PR, sounds like a few more days - 
* PMIx 2.0
   * OMPI 2.0 has a bunch of event notification in orte and opal
   * OMPI 3.0, because PMIx now has event notification.
      * Debugger attach now flows through PMIx 2.0.
   * IF Open MPI want to support PMIx 1.x series (via external) in OMPI 3.0, someone will have to write notification support. [Issue 3660](https://github.com/open-mpi/ompi/issues/3660).
      * It WILL compile with external PMIx 1.x, and will run many things, but without event notification support, you can't attach debuggers.
   * OMPI 3.0 (default configure) doesn't work with SLURM 17.x
      * Default out of the box results in launch failures.
      * Don't know what it would take to fix this.
   * Direct Launch is all handled by SLURM, so PMIx isn't involved.
   * Brian will follow up with Ralph about running with earlier SLURM, but not SLURM 17.x  Might be a different issue.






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
* Still seeing some 'make check' errors has been fixed.
   * IBM still seeing a hang in 'make check' - must be ppc64le specific.  No timeout.
* 32bit compiler stuff fixed in pmix fix.
* Geoffroy Vallee - still seeing some problems disabling make check.
* MPI_Send_receive_replace - got fixed.
* Timeouts are all CUDA related - nvidia.
   * still there.
* Issue: Redhat stock autoconf (rather than build our own)
* Need a maintainer for rankfile mapper.
   * IBM will take up maintaining rankfile mapper from Ralph.



### MTT Dev status:
* Intel making lots of progress.  Nice features, but not sure how to make the transition.
* .ini files would need to be transitioned across because python doesn't support funclets.
* Does everyone have to transition the same day, or can the transition be one by one.
   * Yes, everyone can transition in their own time.

---
### Exceptional topics
* Face2Face [[Meeting-2017-07]]
   * Date: July 11-13 (9am Tuesday - noon on Thursday.
   * Cisco has booked space in Chicago.
      * Cisco has reserved some space right next to O-Hare  (can get shuttle to hotel).  
         * we have met there before.
      * Jeff will come in Monday evening.

---
### Status Updates:
* Amazon - bringing much more testing online, and CI processes.
   * v3.0.0 Release work
   * Improved Jenkins infrastructure. Hopefully some changes yesterday (in Jenkins setup at Amazon) will make it run a little faster.
* Travis is now officially deactivated.  No longer using Travis.

### Status Update Rotation
1. Amazon
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
