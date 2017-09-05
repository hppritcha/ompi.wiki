# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen (IBM)
* Artem (Mellanox)
* Ralph Castain (Intel)
* Howard
* Brian Barrett
* Todd Kordenbrock
* Jeff Squyres (Cisco)
* Joshua Ladd
* Joshua Hursey
* David Bernholdt
* Thomas Naughton
* Geoffroy Vallee
* Nathan Hjelm
---

## Agenda

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
* Nothing new to report.

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* v2.1.2
   * Howard put out an RC last week.
   * Wants to put out a new RC that includes some fixes.
   * PMIx 1.2 might have added a requirement for a newer version of automake
   * README update from Paul Hargrove.
   * Allinia still seeing intermittent issues in v2.1.2 release candidate [Issue 3660](https://github.com/open-mpi/ompi/issues/3660)

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestone/17)
* Didn't get an RC out.
* Discussed and agreed to [PR4167](https://github.com/open-mpi/ompi/pull/4167)
* Josh Hursey's Patch for Dynamic components linking against their project library.
    * 
* Someone's saying DBM is still not fully operational in v3.0.x.  Took it out of known issues because we thought it was working.  Adding back to Readme.
* [Issue3299](https://github.com/open-mpi/ompi/issues/2399)
   * Should fix it for v3.0.x, but don't hold v3.0.0 for it.
* Schedule
   * Get a Beta Out tomorrow Morning.

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* libpmix failed in linking against libopal.
   * atomic opal_atomic - 64bit in 32bit?  In PMIX?
   * Nathan merged in something on Sept 1st.

---
## MTT / Jenkins Testing
* NFS path testing - Annoying check in opal, and associated test.
   * Intent to ensure we don't put shared memory filesystem components put into NFS locations.
   * Failed on Cray.  Fragile test.  Lets fix the test to more portable, and not touch many filesystem things, or remove.
   * Probably doesn't belong in make check.
   * A developer might want to look at this, but a user probably doesn't want to do this.
   * Has performance implications, if shared memory components are put onto NFS.
   * We have had users who got bit by this, but Make Check might not have been their answer.
   * Brian will file an issue.
* Brian is going to add -m32 builds to our test suite.
   * But not actually IA32 hardware, but close enough.
* Brian tried some new ways of building the tarball, but it failed... so dealyed until Thanksgiving.
* Root filesystem on webserver failed, because jenkins failed.
   * increased the log rotation to prevent this, but last debian update overwrote the log rotation updates...
   * So it was causing too many logs to be preserved.
   * Server tries to reach out to MacOS Jenkins server, but fails and logs that failure.  happening continuously.
      * Will work with Nathan to have his server update jenkins, not jenkins reach out.


### Review [Master MTT testing](https://mtt.open-mpi.org/)
* 

### MTT Dev status:
* Added some Spawn tests to MTT in ibm-dynamic.
   * Can't find executable, due to current working directory.  C works, but Fortran fails.
* Thanks to Mellanox to renaming MTT tests so they all follow the same naming convention.
* Amazon started submitting 'intel_mpi' tests to our MTT.
   * There for the purpose of comparison.
   * Want to do for MPICH also.

### Jenkins CI

### Next Week Discussion Points.
* Schedule for NEXT v3.x release (Branch and Ship)
* Like to enable -Werror.  We've gotten sloppy.
   * Could target this for v3.1.0.  (or later, need to discuss).

## Master
* Some things missing out of SHMEM - Issue4098
* userlist talking about ROCE issue
* PR4121 - fixes component linking model to link against project level library.
   * Couldn't figure out something that would work well with automake.
   * Only adding one library to each component.
   * Josh wrote a script to inject these libraries across the whole tree

## Master testing
* Cisco added a bunch of new mtt platforms, but not sure why the v3.0.x tests didn't run in last 48 hours.

## Exceptional topics
* Container folks contacted Ralph about issues.
   * Open MPI issues with containers.
   * Is Open MPI going to consider supporting building with one version and running with another version through major series.
      * we've always said if you build app with v2.0.0, it will run with all versions of v2.x.x.
   * some containers are putting orte inside container and some are putting it outside the container.
   * In Docker people tend to put the orted in the container.
   * v2.0.x and v2.1.x has the same version of PMIx in it.  ABI stayed the same, but some handshake or something.
   * Starting with v3.0.0, we should build tests with v3.0.0 and do testing to ensure they run with future v3.x.x for ABI.


* Next face-to-face meeting
  * Jan / Feb
  * San Jose, Portland, Albuquerque, Dallas

---
### Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]