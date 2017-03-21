# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Artem Polyakov
* Brian Barrett
* Geoffroy Vallee
* Howard
* Josh Hursey
* Joshua Ladd
* Ralph
* Todd Kordenbrock

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### v2.0.x
* No news is good news.

### Review [Milestones v2.1.0](https://github.com/open-mpi/ompi/milestones/v2.1.0)
* Lets release 2.1.0 today.  It shall be done.
* PMIx will also release 1.2.2 today
* We'll wait a week or so before we apply 2.1.1 fixes to that branch.



### [Milestones v3.0.0](https://github.com/open-mpi/ompi/milestones/v3.0.0)
* We branched for v3.x - So don't forget to PR over to v3.x when PRing over to v2.x
* Everything is off the whitelist, except PMIx.
* PMIx - reason we're doing an accelerated v3.0
* Discussed PMIx PR 3194 - got pushed to v3.1
* Whitelist [Issue 3107](https://github.com/open-mpi/ompi/issues/3107)
* UCX got in.
* 
* What else is on Chopping block for v3.0.0?
   * Remove Yoda.
   * MxM MTL can go, but Yalla must stay.
   * For OSes, we'll say whatever one is running on Nathan's little MTT box.
   * 32bit Linux is a challenge.
   * Should remove ARM? Solaris? - Howard and Brian will reach out. 
   * Compilers is a mix.
   * which nVidia GPUs?
   * Should we remove SM/BTLs?
* Brian it's not in Master right now, and not a bug affecting customers, we should not do a bunch of code work to remove stuff for v3.0 due to aggressive schedule.
   * Others liked this concept.

# PMIx v2.0 status
* Ralph working on job control monitoring RFC.
* Just finishing integration of this.
* And Only other major piece is the messaging compatibility piece.
* Still on track.

### AWS Testing
* No status this week.

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)


---
### Review [Master MTT testing](https://mtt.open-mpi.org/)

### MTT Dev status:
* Thoughts about removing Travis?
   * Can turn off MAC parts of Travis, but nervous to turn off other Travis until after AWS is online.
   * Should do a comparison of coverage of Travis and what others are testing.

---
### Exceptional topics
* We should begin thinking about scheduling our next face to face.
   * Geoff will put out doodle for June and July and begin to nail down a schedule.

---
### Status Updates:
*

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
