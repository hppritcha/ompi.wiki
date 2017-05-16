# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Geoff Paulsen
* Jeff Squyres
* David Bernholdt
* Geoffroy Vallee
* George
* Howard
* Nathan Hjelm
* Ralph
* Sylvain Jeaugey
* Thomas Naughton
* Todd Kordenbrock

---
## Agenda
### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
*

### 1.10.7
* releasing today unless anyone says "wait".   no one said "wait".


### 2.0.3
* We still have some ARM issue 
   * What does our distro-repackagers for example Fedora / Debian do?
   * If distro repackagers see that 32bit isn't working, do they still release 64bit?
* Still planning to ship v2.0.3 despite Pasha and Oreon's Issue 2643
* Open HPC is on Open MPI 1.10.6.
   * Ralph will ask if they can upgrade.
* Current schedule is start RCs May 23rd (or so).

### Review [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestones/v2.1.2)
* v2.1.1 Shipped last week!!!
* Howard has begun merging stuff into v2.x
* Question on PR3427 - remove ugenie ___ call.  Work in Progress - Nathan will get to next week.  Not a current bug.
* Issue 3442 - 32bit builds are busted, probably affects v2.1.x also. 

### Review [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* PMIx update:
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
* Brian has NOT yet done the branch renaming thing.
* Some confusion as far as which DAY of the month (1st, 30th)?
   * Last Face 2 Face discussed the 15th as the release date.
* Would people be okay doing a release candidate without the PMIx regression?
   * With a restriction that launching SLURM 16.05 configured with PMIx will fail.
   * Fallback would be to configure Open MPI PMIX external to use the PMIX the SLURM was configured with.
* Shoot to have a release candidate on the 23rd with new PMIx changes in.
* Should talk at the developer's meeting if we should merge instead of cherry pick.


### Review [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* 

---
### Review [Master MTT testing](https://mtt.open-mpi.org/)
* When having discussion about a PR, please ONLY PR it to master, and only after the discussion has completed, PR that to other branches.  Multiple PRs for "the same" content confuses the discussion.

### MTT Dev status:
* Made a change to ONLY allow Open MPI community members trigger build / test of PRs to prevent possible malicious commit PRs.


---
### Exceptional topics
* Security FYI.
   * When you create a PR from a fork to a repo, GitHub opens up the branch permissions for all folks with write access to the REPO.
      * Anyone can even rebase your private fork's branch.
   * GitHub assumes that projects have code-czars "maintainers" who may want to modify your private forks.
   * When you create a PR, there is a check-box off to the side "allow edits by maintainers to modify PR".
      * Most users assume that this check-box only refer to PR title, and comments, not actual Content.
   * As a Policy we agree that good community behavior would be to NOT do this, and only talk to the person before changing anything in their fork.
   * Before this announcement, we thought that forks were always private... but not once you create a PR.
* Request for folks to conclude discussion about [PR2941](https://github.com/open-mpi/ompi/pull/2941)
   * Jeff will refresh and comment on.
* Face2Face - 
   * Date: July 11-13
      * Nathan can come to Chicago, but not Dallas.  IBM can send more folks to Dallas, but not Chicago.
      * consent was for Chicago (Book to OHARE).
   * Cisco has space in Chicago (amazon does too if that falls through).
      * Jeff will update [[Meeting-2017-07]].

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
