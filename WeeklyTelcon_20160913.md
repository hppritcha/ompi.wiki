# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Josh Hursey
* Jeff Squyres
* Artem Polyakov
* Brad Benton
* Brian Barrett
* Edgar Gabriel
* Howard Pritchard
* Josh Ladd
* Nathan Hjelm
* Ralph Castain
* Ryan Grant
* Sylvain Jeaugey
* Todd Kordenbrock
* Geoff Paulsen

---
## Agenda
### Review 1.10
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v1.10.5]]
* 1.10.4
  - Nothing new to report

### Review 2.0.x
* [[Wiki|https://github.com/open-mpi/ompi/wiki/Releasev20]]
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v2.0.2]]
   * 2.0.2 in preparation
     - Will create branch 2.0.x
     - 2.x branch will see the 2.1.0 PRs merged in once the 2.0.x branch is created
   * 2.1.0
     - Most PRs marked as RM approved
     - Discussion on a few other other items
   * [[Blocker 2.0.2 issues|https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3Ablocker+milestone%3Av2.0.2]]
     - [[Issue 2075|https://github.com/open-mpi/ompi/issues/2075]]
        - Non-issue since `SIGSEGV` is not forwarded.
     - [[Issue 2049|https://github.com/open-mpi/ompi/issues/2049]]
        - Ticket updated
     - [[Issue 2030|https://github.com/open-mpi/ompi/issues/2030]]
        - MTT seems to be the only place to reproduce
        - Might be a debug build related issue in usage of `opal_list_remove_item`
     - [[Issue 2028|https://github.com/open-mpi/ompi/issues/2028]]
        - `yoda` needs to be updated for BTL 3.0
        - 2.1 will not be released until `yoda` is fixed
        - Propose: Remove `yoda` from 2.1, and move to `ucx`
     - [[Issue 1831|https://github.com/open-mpi/ompi/issues/1831]]
   * [[Blocker 2.1.0 issues|https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3Ablocker+milestone%3Av2.1.0]]
     - [[Issue 2072|https://github.com/open-mpi/ompi/issues/2072]]
     - [[Issue 2067|https://github.com/open-mpi/ompi/issues/2067]]

* Ralph sent out proposed language for new Contributor agreement.  Need to talk to legal departments.
   * We've always had [[by-laws on wiki|https://github.com/open-mpi/ompi/wiki/Admistrative-rules]]
   * Folks should comment, so we don't iterate with legal too many times.
   * Once we've finalize, we need to have an official vote.


### New Agenda Items:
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


---
### Status Update Rotation
1. LANL, Houston, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]