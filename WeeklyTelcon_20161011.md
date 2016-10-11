# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Brad Benton
* Brian
* Howard Pritchard
* Josh Hursey
* Joshua Ladd
* Ralph
* Ryan Grant
* Sylvain Jeaugey
* Todd Kordenbrock


---
## Agenda
### Review 1.10
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v1.10.5]]
* 1.10.4
   * Still Nothing new.  No one raised any issues at this time.

### Review 2.0.x
* [[Wiki|https://github.com/open-mpi/ompi/wiki/Releasev20]]
   * 2.0.2 - Schedule, no drivers right now.
       * Probably want to do it.  2.0.1 does have some problems.  Nvidia couldn't even build.
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v2.1.0]]
   * 2.1.0
     - PMIx 1.2.0 stuff.  Artem has been working away.  Thinks we have final set of commits needed, and stacked up.
        - Looking to merge tomorrow and test.
        - Hope to have a PR on Friday (optimistically)
        - ABI support IBM wants for Queries, not in 1.x
        - Will NOT change the PMIx Framework, but will update the PMIx component.
        - PMIx external should not need changes.
        - Probably should update the Open MPI master, before we put them into the 2.x branch of Open MPI.
     - Ralph would like to update OMPI master with PMIx master to get coverage for features that are coming in with PMIx 1.2.0.
        - This will cause some changes for components that call PMIx, but worth it to get test coverage in master before PMIX 1.2.0 rev.
     - Ralph would like to get Roseta stone done in next 2 weeks for super computing.
     - PMIx dstore configure off by default for 2.1.0, but on in master now to get better testing.
     - Schedule - looking risky for end of month.
        - yoda work won't happen until after PMIx work is complete and in.
        - Coming up to supercomputing
        - Two blocker issues, that have to be done.
        - Mellanox wants OMPI 2.1.0 out by end of month.
        - IBM needs content, but early 2017 is possibly okay, but want to be sensitive of Mellanoxes need too.
        - Community would like to do As soon as possible, just realizing the challenges of end of the year schedule.
   
2113
2149
2180 
2176 - Add an experimental ability to skip the RTE barriers.
     - Mellanox says UCX supports this, so it would be nice on UCX.  
        - Need to tell people this won't work if not using UCX (or network that doesn't need it)
        - Would like information how UCX supports communication to a non-existant remote process.

     - Mpool Rcache re-write [[PR2101|https://github.com/open-mpi/ompi/pull/2101]].  Nathan reverted all of the spot fixes, and then applied all of them.
        - Nathan has 2 more PRs for trivial features he'd like to add.
           - Add flag enumerator to mca base - one of the cherry-picks will be much harder if it goes in before.
           - Been on master for many months, but many many cherry-picks, so PLEASE review.
        - Affects every BTL, been couple of different 
        - Goals: clear interface between mpool and rcache.  supports memkind.
        - orthogonal to memhooks, because only affects internal allocations.
        - confusing, because it used to be very confusing, but NOW is separating this out.  All explicit, allocations, and then separate registrations.
     - C++ wrappers for OSHMEM - Failed Jenkins but passes by hand.  Resolve before merging.
     - PMIx 2.0
        - Progress with Artem and Josh - Changed directions to use 1.1.2 + dstore shared memory.
        - probably not end of the week.
     - Vader out of order issue (single threaded case):
        - Relying on OB1.  When you setup fastbox, everything must go through fastbox.  When fastbox is full, everything goes on a queue to be processed later.
        - Fix could be to only preserve a fastbox if nothing on pending list... but that causes performance implications.
        - Easy enough to fix, can make 2.1.0
        - No expected effect on vader multi-threaded.
     - Vader multithreaded - All we care about is threading in the context of a thread.  Not for 2.1.0.  This will require a redesign.
        - May be research.
        - Ordering with multiple threads means something different than in single thread.
        - Sequence numbers (Per MPI_Send()) are problematic in multi-threaded modes.
        - If you have multiple routes, you need sequencing.
        - What to do in multiple thread case... needs to be pushed to a redesign.
     - In Master can use PMIx 2.0 with external.  In Master, internal component has already upgraded to 3.0.
     - IBM and Mellanox, along with Nathan and Howard (LLNL) will meet to discuss getting this work done quickly for OMPI 2.1.0.
* GITHUB Tags / Milestones - not well documented in wiki.
   * push-back tag - means it's gone back to the author.
   * Other tags have changed meanings over time.

* Discussion on Giles OSHMEM - onexit [[PR2121|https://github.com/open-mpi/ompi/pull/2121]]
   * Seems okay, not sure what the purpose of it.
   * Need to ask Giles why he wants this.
   * Giles said on PR2120 that it was addressing a corner-case (--enable-static or --disable-visibility).


* SPI - http://www.spi-inc.org/
   * getting people to approve of these.
   * We'll be on Oct 12th Agenda.  Once they formally invite us, then we have 60 days to agree / decline.
   * Works solely on a volunteer basis, so very inexpensive.
   * End of September for soliciting feedback on using SPI.
   * Open MPI will hold a formal vote after we receive the formal invite (in mid-to-late-December?)
   * Tennessee owns the logos, but they will recreate with meta-data giving them to open source.

* New Contribution agreement / Consent agreement / Bylaws.
   * Will need a formal vote by members.
   * End of October for discussion of new contributor agreement / bylaws.
   * After that we'll set a date for voting.


### New Agenda Items:
* New Contributor agreement
  - https://github.com/open-mpi/ompi/wiki/Proposed-New-Bylaws
  - [[by-laws on wiki|https://github.com/open-mpi/ompi/wiki/Admistrative-rules]]
* [[EuroMPI 2016|http://www.eurompi2016.ed.ac.uk/]] In Edinburgh - Spet 25-28
  - [[MPI Forum|http://www.eurompi2016.ed.ac.uk/mpi-forum]]: Sept. 21-23
  - People might be traveling next week

### Review Master MTT testing (https://mtt.open-mpi.org/)
* 

### MTT Dev status:
* 

### Website migration
* 

### Open MPI Developer's Meeting
* Date of another face to face.  January or February?  Think about, and discuss next week.
* Geoff will put up a doodle to solicit input.


---
### Status Update Rotation
1. LANL, Houston, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]