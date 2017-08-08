# Open MPI Weekly Telcon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees
* Josh Hursey (IBM)
* 

---
## Agenda

### Review [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
* 

### Review v2.0.x [Milestones v2.0.4](https://github.com/open-mpi/ompi/milestone/29)
* 

### Review v2.x [Milestones v2.1.2](https://github.com/open-mpi/ompi/milestone/28)
* 

### Review v3.0.x [Milestones v3.0](https://github.com/open-mpi/ompi/milestones/v3.0)
* 

### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr%20is%3Aopen%20base%3Amaster)
* `make check` failure with opal_fifo/opal_lifo issue found by CI tests
  - Here is one example from PR #4028
    - https://jenkins.open-mpi.org/jenkins/job/open-mpi.pull_request/989/
```shell
make[4]: Entering directory '/PATHTOTESTDIR/src/test/class'
PASS: opal_bitmap
FAIL: opal_hash_table
FAIL: opal_proc_table
FAIL: opal_tree
FAIL: opal_list
FAIL: opal_value_array
PASS: opal_pointer_array
FAIL: opal_lifo
FAIL: opal_fifo
============================================================================
Testsuite summary for Open MPI Run Time Environment gitclone
============================================================================
# TOTAL: 9
# PASS:  2
# SKIP:  0
# XFAIL: 0
# FAIL:  7
# XPASS: 0
# ERROR: 0
============================================================================
See test/class/test-suite.log
Please report to http://www.open-mpi.org/community/help/
============================================================================
```

---
## MTT / Jenkins Testing

### Review [Master MTT testing](https://mtt.open-mpi.org/)
* 

### MTT Dev status:
*

### Jenkins CI
*

---

## Exceptional topics

* 


---
### Status Updates:

### Status Update Rotation
1. Mellanox, Sandia, Intel
1. LANL, Houston, IBM, Fujitsu
1. Amazon,
1. Cisco, ORNL, UTK, NVIDIA

---
### Back to 2017 [[WeeklyTelcon-2017]]
