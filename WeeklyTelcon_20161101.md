# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees


---
## Agenda
### Review 1.10
* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v1.10.5]]
* 1.10.x
   * Still no drivers for a 1.10.5.

### Review 2.0.x
* [[Wiki|https://github.com/open-mpi/ompi/wiki/Releasev20]]
   * [[#2234 COMM_SPAWN broken|https://github.com/open-mpi/ompi/issues/2234]]: status?
     * Jeff confirmed that [[2215|https://github.com/open-mpi/ompi/pull/2215]] CID rewrite stuff fixes the issue for v2.x.
     * Nathan to look at seeing if we can get a smaller version for v2.0.x.
     * Report from Orion P: we need to fix COMM_SPAWN for v2.0.x
   * [[#1831: Communication rate degradation|https://github.com/open-mpi/ompi/issues/1831]]: status?
     * Arm's graph doesn't show 2.0.x results.  Will have to ask.
   * C++ compile error -- missing a PR from master (remove useless / duplicate commit).  It's on v2.1.
     * PR'ed the fix to v2.0.x.
   * v2.0.2 schedule:
     * Close bugs this Friday, Oct 28
     * Aim to release Fri Nov 4
   * Do we *require* IPoIB for the openib BTL?
     * If so, we should document it.
     * https://github.com/open-mpi/ompi/issues/2326
   * Should we remove `--enable-btl-openib-failover?`
     * @swise has volunteered to remove the code.
     * https://github.com/open-mpi/ompi/issues/2228
   * New issue from yesterday: neighborhood collectives
     * https://github.com/open-mpi/ompi/issues/2324
   * Yoda:
     * how did the testing go last week?
     * If the fix is a one-liner, can we get it in v2.0.x?

* [[Milestones|https://github.com/open-mpi/ompi-release/milestones/v2.1.0]]
   * 2.1.0
     * PMIx 1.2.0: status?
       * [[PR 2286|https://github.com/open-mpi/ompi/pull/2286]]: will update to PMIx v1.2.0rc1.  Testing is looking good.  Two outstanding issues -- both should be done this week:
         * Update to Get
         * One thing Boris is working on.
       * Estimate release PMIx v1.2.0 this time next week.
       * People please try it out!
     * Yoda BTL fixes: status?
       * Boris has been doing some testing.  Just finding a fragmentation issue so far -- should be a 1-line change.  Working on it, but should be able to open a PR soon.

* Master dev
  * [[PR #2285|https://github.com/open-mpi/ompi/pull/2285]]: enabling orte to use libfabric
    * Please go test it!
    * Uses RDM messaging
    * @hppritcha would like to test, but will not be able to test until next week

* SPI - http://www.spi-inc.org/
   * Still waiting for official invitation

* Discussion about Nightly snapshot versioning.
   * Jeff proposed a nomenclature.  Has not been implemented yet.

* MTT change to AWS
   * Status

* OMPI BOF is Wed Night at SC16

### New Contribution agreement / Consent agreement / Bylaws.

* Patent clause protection change proposal.
   * Could put this language in the disclaimer signoff.
   * Either don't care or want to change this.
* Official notice: Members will hold a formal vote in 2 weeks (Oct 25) to vote on new bylaws.
* Comment that driver for this is no longer there, since they've become a member.
* Comment that this new bylaw is driving towards way other open source projects are managing this.
* Comment that 2 week notice for official votes is highly preferable.
* Geoff Paulsen will send out notice, and ask for comments to devel mailing list.
* Geoff Paulsen will send out voting notice to devel-core for Oct 25th vote.

Voting results; members:
* Cisco: yes
* ORNL: yes
* UH: yes
* LANL: yes
* Mellanox: yes
* Sandia: yes
* Nvidia: yes
* Intel: yes
* Inria: yes
* Dresden: absent
* HLRS: absent
* Tennessee: absent
* Indiana: absent
* RIST: absent

Totals:
* Yes: 9
* No: 0
* Abstain/not present: 5

Contributors (no voting privileges, but who expressed an opinion):
* AMD: yes
* Amazon: no opinion
* ARM: conceptual ok
* IBM: yes

### Review Master MTT testing (https://mtt.open-mpi.org/)
* 

### MTT Dev status:
* 

### Open MPI Developer's Meeting
* 

---
### Status Update Rotation
1. LANL, Houston, IBM
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel

---
### Back to 2016 [[WeeklyTelcon-2016]]