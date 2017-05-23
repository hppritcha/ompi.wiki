# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Brian Barrett
* Edgar Gabriel
* Artem Polyakov
* Jeff Squyres (Cisco)
* Geoffroy Vallee (ORNL)
* Howard
* Josh Hursey
* Joshua Ladd
* Murali (LLNL)
* Sylvain Jeaugey
* Todd Kordenbrock

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### 1.10.7
* Tagged and released last week.
* Tag Kerfuffle:
   * It was originally tagged in the wrong place (in master).
   * It was deleted, and recreated in the correct place.
   * HAVE disallowed forced pushes on master.  (Don't know if it applies to tags or not).
   * Please delete your old repos and use a new one (with this new tag) to make things sane again.

### 2.0.3
* We still have some ARM issue 
   * What does our distro-repackagers for example Fedora / Debian do?
   * If distro repackagers see that 32bit isn't working, do they still release 64bit?
* Still planning to ship v2.0.3 despite Pasha and Oreon's Issue 2643.
   * pinged him a while ago, and no progress on this. 
* Current schedule is start RCs May 23rd.
   * Need to update News and .so versions.  Maybe May 24th.
* There are a lot of issues on v2.0.x.  We'd like to move these to either v2.1.x or v3.x  Do we need to fix them in v2.0.x?  or beyond?
   * EVERYONE please review open v2.0.x Issues.
   * Close them if it's already addressed.
   * Move them if needed.

### Review [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestones/v2.1.2)
* Someone commented on a Closed Issue 1162 - looks like we missed a 1.10 bugfix in 2.1.1
* A bunch that still need reviews.
* Issue 3442 - 32bit builds are busted, probably affects v2.1.x also.
   * Could be exotic architecture issue, or possibly just our CMA glue isn't right.  CMA seems to be masking the issue?

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* v3.x update to v3.0.x change send out an email this afternoon, another go this weekend.
   * Will invalidate any PRs to the v3.x that are still open, so those will need to be re-PRed.
* When we did v2.x we pulled out Checkpoint Restart out of master, and then remove it from v3.x/v3.0.x also.
   * Brian will do this after the rename.
* Schedule for v3.0.0
   * We're behind.
   * Not sure if we're ready for a CR when the runtime isn't ready.
* PMIx update:
   * PMIx team has updated
   * Cross version update is out there, but not working correctly.  No shmem either.
   * what's IN, seems to be working well other than dynamics (due to back end mapping system).
   * one thing that needs to be done (internal stuff is looking okay)
   * Need someone to look at external PMIx v1.2.2 and run with SLURM.
      * Artem reported orte integration in external PMIx is broken.  Issue PMIx 3200 -not resolved.
      * Nathan could look at.
   * Could we NAME PMIx something?  Yes, quite possibly, Ralph will talk with PMIx community so that Open MPI v3.0 can go out with SOME PMIx versioned quantitity... possibly PMIx v2.0.0 (without compatibility).
* Brian would like to do a Release Canidate next week.
   * Howard would like to push the release canidate back a bit more.
   * Want to do due-dilligence to ensure that all bugfixes in v2.x is in v3.0.
* PR on master 3441 - slightly disturbing, and had to do some other changes to get it to merge into v3.0.
* Brian has NOT yet done the branch renaming thing.  We still see v3.x not v3.0.x
   * Mohan will mention this to Brian, but he's out this week.

### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* 

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* Amazon is not testing SuSE right now, but they are testing SLES.
* Amazon is about to add ARM with Pasha (ARM). - isn't stock ARMv8, 64bit.
* Amazon is trying to track down a testing failure, that they're seeing.  Probably not the specific PR that failed, but mpirun hung.
* Don't have a great way to bot:retest:ARM because of the way that Jenkins works.
   * Don't stress about it too much.
* Edgar - UH Platform should be back today.

* Geoffroy Valle - found a bug in PGI.  He's starting to push master more.  Running tests and successfully pushing back.

### MTT Dev status:
* A bunch of PRs put in last week by Intel.  Things are running well enough to begin pulling in Giles ini files.
* Intel has an intern who's helping.
* Ralph wanted to write a python script to read the perl ini files.
* Made a change to ONLY allow Open MPI community members trigger build / test of PRs to prevent possible malicious commit PRs.


---
### Exceptional topics
* This week re-reiterated Security FYI.
   * When you create a PR from a fork to a repo, GitHub opens up the branch permissions for all folks with write access to the REPO.
      * Anyone can even rebase your private fork's branch.
   * GitHub assumes that projects have code-czars "maintainers" who may want to modify your private forks.
   * When you create a PR, there is a check-box off to the side "allow edits by maintainers to modify PR".
      * Most users assume that this check-box only refer to PR title, and comments, not actual Content.
   * As a Policy we agree that good community behavior would be to NOT do this, and only talk to the person before changing anything in their fork.
   * Before this announcement, we thought that forks were always private... but not once you create a PR.
* Request for folks to conclude discussion about [PR2941](https://github.com/open-mpi/ompi/pull/2941)
   * Jeff will refresh and comment on.
* Face2Face [[Meeting-2017-07]]
   * Date: July 11-13 (9am Tuesday - noon on Thursday.
   * Cisco has booked space in Chicago.
      * Cisco has reserved some space right next to O Hare  (can get shuttle to hotel).  
         * we have met there before.
      * Jeff will come in Monday evening.

---
### Status Updates:
* Geoffroy Vallee - Starting to run MTT Open MPI v3.x and Master on Oakridge systems.
   * Running into a few issues with PGI and LSF.
   * Josh Hursey (IBM) is helping.

### Status Update Rotation
1. Cisco, ORNL, UTK, NVIDIA
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu

---
### Back to 2017 [[WeeklyTelcon-2017]]
