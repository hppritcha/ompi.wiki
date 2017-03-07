# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Artem Polyakov
* Brian Barrett
* David Bernholdt
* Edgar Gabriel
* Geoffroy Vallee
* Howard
* Josh Hursey
* Ralph
* Joshua Ladd
* Nathan Hjelm
* Thomas Naughton
* Todd Kordenbrock
* Ryan Grant

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### Review [Milestones v1.10.6](https://github.com/open-mpi/ompi-release/milestones/v1.10.6)
* No plans for a v1.10.7.

### Review [Milestones v2.1.0](https://github.com/open-mpi/ompi-release/milestones/v2.1.0)
* [rcache 3013](https://github.com/open-mpi/ompi/pull/3013) - rcache broken in all verison.
   * big-hammer workaround for v2.0 and v2.1 Don't hook madvise.
   * For 3.0 need to 
   * Registration cache is a bottleneck, and will always hit issues like this if we hook madvise.
   * PR 3013 - might not be necessary if create new PR that does NOT hook madvise (remove a function pointer).
      * PR 3013 is an optimization, not bad, but really need to remove madvise.  Nathan will Merge PR3013 now.
      * PR 3013 is not NEEDED for v2.1, so just going into master / v3.0.
   * Ask Nathan to create v2.x, and v2.0.x and master PRs that remove hook of madvise.
   * Does this necessitate a v2.0.3 release?  Have to be doing malloc and free in threads.
      * Failure-mode threads deadlock, not silent memory corruption.  Does not affect 1.10 (using pmalloc hooks).
* 3 issues on BSD and various flavors.
   * 3 are PMIx related.  Include file missing, Josh already put up PR for.
   * oob 3115 dlopen failing to find files, but happening 20%.  Open BSD on i386.  getcwd() is missing.
   * NetBSD on AMD64 - not sure how common this is.
   * Artem and Paul are looking into [Issue 3117](https://github.com/open-mpi/ompi/issues/3117) - Waiting to hear if it's easy to fix. 
* Taking one from Edgar: https://github.com/open-mpi/ompi/pull/3105 since we're doing another RC (for rcache fix).
* Only Blockers for v2.1: Issue 3117, and unhooking madvise.


# v3.0
* PMIx - reason we're doing an accelerated v3.0
* Whitelist [Issue 3107](https://github.com/open-mpi/ompi/issues/3107)
* UCX has it's own Multithreading API that needs to be enabled.  UCX is thread safe.  Inside UCX PML
   * allocator will be inside of OSHMEM.
   * Sounds reasonable (component level stuff).
* DELAYED TO v3.1 - Info Keys - IBM Do an Audit with what was posted last week from MPI Forum and rebase.
   * [PR 2941](https://github.com/open-mpi/ompi/pull/2941).
   * Open-MPI currently doesn't implement.
      * Concerned about Don't want to implement something if it's NOT going to be solid.
   * Nathan would like to have it into v3.0, but not necessary.
   * Sounds like everyone is okay with delaying this to v3.1, but want to get it into Master soon.
* Updated internal hwloc DELAYED to v3.1.  Still support latest hwloc via external.
* Big Elephant in room is PMIx v2.0, it's not released yet, but it's being Whitelitsted, but we need to branch v3.0 soon to make June 15 release.
* 43 Issues against v3.0 out there.  Feature / Enhancements based ones just be punted to v3.1.
* 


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
* Pushed [configure issue](https://github.com/open-mpi/ompi/pull/3039) to v2.1.1.
* What about issue of significant performance degradation on v2.x?
   * Seems fine.
* Jeff reved the shared libraries versions by 10.  See commit log on VERSION.

### Review [Milestones v3.0.0](https://github.com/open-mpi/ompi-release/milestones/v3.0.0)
* Does it make sense to shoot for a June 15th v3.0 rather than a v2.2?
   * Yes, this still makes sense.
* Can we branch v3.x soon?
   * Still have a few White Listed features:
      * Hook Framework - can go in before branch.
      * Removing Internal hwloc component - 
      * PMIx 2.0.0 - April is more realistic.
   * After that, just bugfixes only.
* What about back-end mappers?  RR2 mapper Nathan was going to test.  
   * Couple hundred nodes helps tell if this significantly reduces launch time.
   * Takes a 40MB message, down to 15MB and then compresses this to ~600 bytes.  Pushes mapping to backend, so mpirun just sends RegEx.
* Howard wanted to ask about DVM, is this supported in v3.0?
   * Yes, well tested and stable in master.
* v3.0.0 Schedule
   * Aim for branching next Tuesday after meeting.
   * If Howard and Brian has a philosophy, get together and present to community.
* List of committed features for v3.0?
   * What's on Master now, plus white features.
* Testing focus on v2.1 now, and then transition to testing v3.0.0
* Supporting what we test, however we're not still ripping out support for things we're not testing, just clearly delineate levels of testing / support.
* Nathan's been working on a customized libev, but still seeing some threading issues.  It needs some time to develop.  Out for v3.0, but potential for future.

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
*

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
*

### MTT Dev status:
*

---
### Exceptional topics
* We should begin thinking about scheduling our next face to face.

---
### Status Updates:
*

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
