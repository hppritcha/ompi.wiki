# July 2017 Open MPI Developer's Meeting

# Logistics:

July 11-13, 2017

[Date Doodle poll](https://beta.doodle.com/poll/6cprfywavwsh9gws) that was used to determine this date.

# Location:

Will either be Dallas / IBM or Chicago / Cisco-or-Amazon.  IBM, Cisco, and Amazon are checking into availability.

[Location Google form/survey](https://docs.google.com/forms/d/e/1FAIpQLSdtl2xU_yPZr-ugSGylGZNx9fDZTdkXjQNgFvtNmVTU9n_-vQ/viewform) that was used to determine these locations.

# Attendees

Please add your name to the wiki list below if you are coming to the meeting:

1. Ralph Castain (Intel) [likely - waiting confirmation]
2. Jeff Squyres (Cisco) [likely - waiting for confirmation]
3. Brice Goglin (Inria)
4. Brian Barrett (AWS)
5. Mohan Gandhi (AWS) [likely]
6. Shinji Sumimoto (Fujitsu)
7. Takahiro Kawashima (Fujitsu)
8. Nathan Hjelm (LANL)
9. Howard Prichard (LANL)

# Topics to discuss

* Should be forward all `OMPI_` env vars from `mpirun` envoronments to started process environments?
  * If so, should we also for `ORTE_` and `OPAL_` env vars?
  * Or should we only forward `OMPI_MCA_` env vars?
  * Should we make a non-`OMPI_MCA_` prefix that we also forward, but something less than all of `OMPI_`?  (E.g., `OMPI_FORWARD_`, or something better)
* We now have options for merging PRs:
  * Continue the way we do now (merge at current head)
  * Rebase and merge (i.e., much more of linear history)
  * Rebase and squash
  * ...?
* Revisit this old discussion: should we continue cherry-picking from master to release branches?
  * The Git Way is usually to *merge* from master to release branches
  * This puts more emphasis on master to be more stable.  But maybe with all of our new CI, master is more stable these days...?
  * There are pros, cons, and differences: e.g., things wouldn't go on master unless we intend to merge them to release branches.
* Move the entire Open MPI web site behind a CDN?
  * If so, we can remove the mirrors program
* Investigate shared location for OMPI organization secrets/keys/passwords (e.g., LastPass? 1Password? ...?)
* How to better track PRs across multiple release branches?
  * E.g., ensure it has already been merged to master
  * E.g., ensure that we merge at vX only when it has been merged at all desired versions < vX
  * One possibility: should we *always* make an issue, and put a tag on it for each version that a given PR is merged against?
  * Can this be automated via bot somehow?
* Release branch status:
  * v1.10
  * v2.0.x
  * v2.x (i.e., v2.1.x)
  * v3.0.x
* Plans for v4.0.x (recall: new datatype stuff on master is backwards incompatible with v3.0.x -- https://github.com/open-mpi/ompi/pull/3441)
* hwloc integration
  * Easy way to disable hwloc internals such as NVML from OMPI's configure?
  * How to deal with hwloc 2.0 ABI break (2 components?)
