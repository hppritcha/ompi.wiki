# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* Brad Benton
* Brian Barrett
* Edgar Gabriel
* Geoffroy Vallee
* Howard Pritchard
* Josh Hursey
* Joshua Ladd
* Nathan Hjelm
* Ralph Castain
* Ryan Grant
* Sylvain Jeaugey
* Todd Kordenbrock


---
## Agenda
### Review 1.10
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v1.10.5]]
* 1.10.x
   * Still no drivers for a 1.10.5.

### Review 2.0.x
* [[Wiki|https://github.com/open-mpi/ompi/wiki/Releasev20]]
   * [[#2234 COMM_SPAWN broken|https://github.com/open-mpi/ompi/issues/2234]]: status?
   * [[1831#: Communication rate degradation|https://github.com/open-mpi/ompi/issues/1831]]: status?
   * 2.0.2 schedule:
     * Close bugs this Friday, Oct 28
     * Aim to release Fri Nov 4

* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v2.1.0]]
   * 2.1.0
     - PMIx 1.2.0: status?
     - Yoda BTL fixes: status?

[[PR 2181|https://github.com/open-mpi/ompi/pull/2181]] - Lazy wait in 2.x - busy waiting experimenting with giving more timeslice to app / transport, rather than busy waiting.


schedule.
     - Discussed PR2176 - Add an experimental ability to skip the RTE barriers.
        - Mellanox says UCX supports this, so it would be nice on UCX.  
           - Need to tell people this won't work if not using UCX (or network that doesn't need it)
           - Would like information how UCX supports communication to a non-existant remote process.

* SPI - http://www.spi-inc.org/
   * Still waiting for official invitation

* Discussion about Nightly snapshot versioning.
   * Jeff proposed a nomenclature.  Has not been implemented yet.

* MTT change to AWS
   * Status

* OMPI BOF is Wed Night at SC16

* New Contribution agreement / Consent agreement / Bylaws.
   * Patent clause protection change proposal.  - Could put this language in the disclaimer signoff.
      * either don't care or want to change this.
   * Official notice: Members will hold a formal vote in 2 weeks (Oct 25) to vote on new bylaws.
   * Comment that driver for this is no longer there, since they've become a member.
   * Comment that this new bylaw is driving towards way other open source projects are managing this.
   * Comment that 2 week notice for official votes is highly preferable.
   * Geoff Paulsen will send out notice, and ask for comments to devel mailing list.
   * Geoff Paulsen will send out voting notice to devel-core for Oct 25th vote.

### Review Master MTT testing (https://mtt.open-mpi.org/)
* 

### MTT Dev status:
* 

### Website migration
* Done!  No need to be on future agendas.

### Open MPI Developer's Meeting
* Geoff (aka Ralph) will put up a doodle to solicit input.
* http://doodle.com/poll/35khhby2rcq7a9dv

---
### Status Update Rotation
1. LANL, Houston, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]