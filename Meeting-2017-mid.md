# Sometime in mid-2017 Open MPI Developer's Meeting

# Logistics:

[Date Doodle poll](https://beta.doodle.com/poll/6cprfywavwsh9gws)

# Location:

[Location Google form/survey](https://docs.google.com/forms/d/e/1FAIpQLSdtl2xU_yPZr-ugSGylGZNx9fDZTdkXjQNgFvtNmVTU9n_-vQ/viewform)

# Attendees

Please add your name to the wiki list below if you are coming to the meeting:

1. ...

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
