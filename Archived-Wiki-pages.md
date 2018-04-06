The following pages are very old and likely completely out of date.  They are really only kept for posterity and a record of snapshots of design intent at specific points in time of the Open MPI project.

# Random pages

* [[SVN to Git / GitHub migration notes|GithubMigration]]
* Specific ports:
  * [[Microsoft Windows|WindowsPort]]
  * [[Cray XT-3/XT-4|CrayXT3_obsolete]]

# Design Documents

* [[CPU / Network Topology Description|OnHostTopologyDescription]]
* [[BTL Semantics Description (or Discovery, as the case may be)|BTLSemantics]]
* [[Error Messages|ErrorMessages]] How to handle error messages in the Open MPI stack. Also known as OPAL_SOS
* [[Network Failover Support for IB Networks|HCAFailover]]
* [[Hierarchical Topology Framework|HiTopo]]
* [[Cray XE Port|CrayXEPort_obsolete]]
* [[Cray XT|CrayXT3_obsolete]]
* [[Runtime Interposition Project|Runtime_Interposition]] (Code named: Pineapple)
* [[ORTE Out-of-Band v2.0|OOBv2.0]]

# Development Documents

* DRAFT: [[User Migration Guide: 1.8.x and v1.10.x to v2.0.0]]
* DRAFT: [[Developer Migration Guide: v1.8.x and v1.10.x to v2.x]]

# ORTE documents

* [[Hostfile Usage Plan|HostFilePlan]]
* [[Design for IOF 2.0|IOFDesign]]

# Runtime environment

* [[Requirements for a RTE used with Open MPI|RTERequirements]]
* Current state of the runtime
  * [[List of current frameworks and what they do, and diagram of how they interact|OrteFrameworks]]
  * [[Sample use cases showing how frameworks are used|OrteUseCases]]
* [[ORTE Scalability Plan and Measurements|ORTEScalabilityTesting]]

## Features

* [[Generic symbol visibility support|Visibility]]
* [[Heterogeneous support|Heterogeneous]]
* [[multi-lib support|MultiLib]]
  * [[Creating wrapper compilers with 32 & 64 bit support|compilerwrapper3264]]
* [[Fault Tolerance|FaultTolerance]]
  * [[Checkpoint/Restart Process Fault Tolerance|ProcessFT_CR]]
  * [[Multi Automatic Protocols Fault Tolerant Framework|EventLog_CR]]
  * [[On-the-fly Recovery with the Recovery Supervisor/Service (RecoS) Framework|RecoS]]
* [[IPv6 Support|IPv6Support]]
* [[Thread Safety Support|ThreadSafetySupport]]
* [[Implementing Progress Threads|ProgressThreads]]
* [[OpenMPI and Process Affinity: A primer for the hopelessly confused|ProcessAffinity]]
* [[Modex-less Launches: How to get faster and more scalable launches|ModexlessLaunch]]
* [[Process placement|ProcessPlacement]]

## Periodic maintenance / logistics

* [[2014 SVN write access summer cleaning|2014-SVN-summer-cleaning]]
* [[2012 SVN write access summer cleaning|2012-SVN-summer-cleaning]]


# Related projects

* [[OMPI-x|RelatedProjectsOmpiX]]

# Release Documents
* [[Release Methodology | ReleaseMethodology]]
* [[Release procedures|ReleaseProcedures]]
* [[Manual tests to conduct before releasing|ManualReleaseTests]]
* [[Release Manager management of bugs|RMManagementOfBugs]] (in general, may be superseded by individual release managers/series requirements)
* [[v1.7 series|Releasev17]]
* [[v2.x series|Releasev2x]]
