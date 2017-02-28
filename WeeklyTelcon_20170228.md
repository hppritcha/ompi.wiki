# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Josh Hursey
* Ralph
* Joshua Ladd
* Nathan Hjelm
* Thomas Naughton
* Todd Kordenbrock

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### Review [Milestones v1.10.6](https://github.com/open-mpi/ompi-release/milestones/v1.10.6)
* No plans for a v1.10.7.

### Review [Milestones v2.1.0](https://github.com/open-mpi/ompi-release/milestones/v2.1.0)
* PMIx 1.2.1.
   * PMIx 1.2.1 is in!!!
* A commit was missed, and PMIx can fix in PMIx tree.
* Open MPI don't want to wait on a PMIx rev.
* [Issue 3048](https://github.com/open-mpi/ompi/issues/3048)Josh can create a patch for this one fix for Open MPI v2.1 to ship with.
   * Make a README down in component so it's PMIx 1.2.1 + commit.
   * Issue 
* v2.1 RC1 went out last Sunday.  Will do RC2 later today.
   * Some News updates.  Developers, please go read News.
   * Please go read README.
* Confusion about [README Backwards Compatibility](https://github.com/open-mpi/ompi/pull/3055)
   * Static linking, and with containers, want developer's input on this.
* Nathan thinks he can test Open MPI master with both PMIx 1.2.1 and PMIx master.
   * Nathan is still concerned, still sees lots of scaling issues.
   * Not going to hold up v2.1.0 for BSD fix.
* PMIx verbage for Open MPI v2.1.0:  For jobs launched with PMIx: Reduced memory footprint, haven't fixed launch time problem.
   * No mem improvements on Alps and older versions of SLURM (not using PMIx).
* At least one [PR3012](https://github.com/open-mpi/ompi/pull/3012)
   * Bug to scale at O(Nodes) rather than O(procs).
   * This is a specific fix, but it's not complete in that there are similar loops in other places of the code.
   * This, fix did not go into master.
   * This is the most obvious place for this O(procs) loop, but there are others.
   * Need to commit 3011, run overnight, then we can do 3012.
   * Ralph - Additional work to find all the places where we loop over all procs to JUST find local procs.  Would be better to come up with another way to iterate to find all local procs, rather than O(all procs). 
   * OSHMEM has a work-in-progress OSHMEM allocator.  Not super critical, but just awaiting review [PR2717](https://github.com/open-mpi/ompi/pull/2717).
      * Can Mellanox have until end of week to get a review?
      * Jeff and Howard will discuss.
   * Pushed configure issue to v2.1.1.


* Went through blocker list on v2.1.0.
   * Nathan will try to get [Issue 2106](https://github.com/open-mpi/ompi/issues/2106) in today - fail eligantly.
      * Probably not BSD specific, could show up, so adding graceful fail.  Removed blocker.
   * [Bcast Corruption in libnbc](https://github.com/open-mpi/ompi/issues/1763).
      * Hard to fix, without packing.  The problem is that it's picking two different algorithms on each side.
      * We have the work around in, so Not a blocker for v2.1.   Removed blocker and moved to v3.0
   * [Missing a few F08 symbols in C mpi.h](https://github.com/open-mpi/ompi/issues/1475).
      * MPI says all constants are supposed to appear in all headers, regardless of language.
      * Not technically MPI 3.0 compliant without this.  Removed blocker for v2.1.
   * So now, only two blockers are PMIx, and [release checklist](https://github.com/open-mpi/ompi/issues/2989).
   * Do we have a code-complete date?  No new features when PMIx, but bug fixes until we release?
      * We all want to get this out soon.
* Proposal to accelerate Discuss Skipping v2.2, and moving toward v3.0 as soon as v2.1.0 is out (soon!)
   * Proposal was to branch v3.0 "soon", and then release on June 15th.
   * The four month release cycle (off of master) may not be feasible until we have better CI.
      * CI only provides faster turnaround and prevents really bad code going into master.
   * Want to release what we test, but there are many features that we can't test.
      * value in guidelines, but dangerous to set this as a hard rule, because we don't want to kill things that people out there depend on us for.
      * can request community to test Release Candidates.
   * Cutting a release branch, enables vendors to begin their back-end testing.  With the four month cycle, that's
   * We know there are things in Master we need, but probably don't want to back-port to v2.x
      * So probably want to branch v3.0 pretty soon.
      * MTT master doesn't look too bad, but some issues.
   * New proposal doesn't leave much time for new features wanted for v3.0:
   * New features needed for v3.0 on call?
      * hooks framework, ugenie btl
      * put something out on devel.
   * New date-based approach allows us to ship v2.1 and push some non-regression type bugs back to the next release.
   * Write up an email for devel email list that we branch off of master for v3.0 Feb 28th [Action IBM]



### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
*

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
*

### MTT Dev status:
*

---
### Exceptional topics
* External Component renaming of external component symbols.
   * When we first embedding things, they weren't available in distros (at least the levels we are requiring).
   * PMIx - Not in RHEL5 or RHEL6, May be in early adopter phase were we have to carry it with us.
   * libevent - Could use alternative libev, but would HAVE to have downstream fork.
   * hwloc - configure test (do you have hwloc 1.8 or newer), due to a function introduced in 1.8, but looks like we don't actually use it, then most distros would already have hwloc, and it wouldn't be an issue.
   * Would be nice to strip them out, and have the glue to make them work.
   * What would this look like?
      * If we get rid of internal component, we'd still have 1 or more external components to link against various external component libraries.
   * Can we really go back to an hwloc 1.7?    

---
### Status Updates:
*

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
