# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Brad Benton
* Brian
* Edgar Gabriel
* Geoffroy Vallee
* Howard Pritchard
* Josh Hursey
* Joshua Ladd
* Ralph
* Ryan Grant
* Todd Kordenbrock


---
## Agenda
### Review 1.10
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v1.10.5]]
* 1.10.x
   * Still no drivers for a 1.10.5.

### Review 2.0.x
* [[Wiki|https://github.com/open-mpi/ompi/wiki/Releasev20]]
   * 2.0.2 - Schedule, no drivers right now.
       * Probably want to do it.  2.0.1 does have some problems.  Nvidia couldn't even build.
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v2.1.0]]
   * 2.1.0
     - PMIx 1.2.0 stuff.  Artem has been working away.  Thinks we have final set of commits needed, and stacked up.
        - Backward compatibility Fix (not Rosetta Feature).
        - Error handling, Return code cleanup, job info.
        - Since this is slipping out of October, would it be less risky for a NEWER version of PMIx?
           - Open MPI 2.1.0, do we want to Skip PMIx 1.2.0, and go straight to PMIx 2.0.0?
           - Open MPI want's dstore functionality, and potentially some of the APIs IBM was asking for.
           - Depends on timing.
           - Ralph still working on cross compatibility code (ready well before January).
           - If trying to get Open MPI 2.1.0 in December, then intermediate PMIX 1.2.0 or PMIX 2.0.0 may be better.
           - What is limiting factor of going to HEAD?
           - Without Rosetta Stone, not getting additional functionality of going to PMIx HEAD.
           - PMIX 2.0 or HEAD (3.0) Open MPI would have to change OPAL framework level, and ORTE integration. 
               - Backend of existing APIs are stable, but new APIs to support those.
           - If going to use PMIx 1.2, then these two don't have to change.
           - Do we expect major perturbation after PMIx 3.0?   (Only new APIs, no changes to APIs expected).
               - in PMIx 1.2 there were 2 APIs that CHANGEd (not just added).
        - Cherry-picking our way to PMI-x HEAD would be a HUGE amount of work, but drop-in, might not be as much work.
        - It's really in IBM's camp.  Ralph is working in PMIx camp, ready by thanksgiving.
        - Josh is taking leadership for PMIx 1.2 and 2.0 streams.  How much work is it to make this ready, along with Mellanox.
           - Josh Hursey will talk internally and then with Mellanox, and then Ralph.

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
     - Discussed PR2176 - Add an experimental ability to skip the RTE barriers.
        - Mellanox says UCX supports this, so it would be nice on UCX.  
           - Need to tell people this won't work if not using UCX (or network that doesn't need it)
           - Would like information how UCX supports communication to a non-existant remote process.

* GITHUB Tags / Milestones - not well documented in wiki.
   * push-back tag - means it's gone back to the author.
   * Other tags have changed meanings over time.


* SPI - http://www.spi-inc.org/
   * Open MPI vote to be in SPI may be delayed a month.
      * SPI's Official notice to mailling list had some issues.  Some non-board members only finding out yesterday.
      * General population needs to know, in case they know about possible pending lawsuits against new members.

* New Contribution agreement / Consent agreement / Bylaws.
   * Official notice: Members will hold a formal vote in 2 weeks (Oct 25) to vote on new bylaws.
   * Comment that driver for this is no longer there, since they've become a member.
   * Comment that this new bylaw is driving towards way other open source projects are managing this.
   * Comment that 2 week notice for official votes is highly preferable.
   * Geoff Paulsen will send out notice, and ask for comments to devel mailing list.
   * Geoff Paulsen will send out voting notice to devel-core for Oct 25th vote.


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
* Geoff will put up a doodle to solicit input.


---
### Status Update Rotation
1. LANL, Houston, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]