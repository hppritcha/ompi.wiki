# Open MPI Developer's Face-to-Face Meeting

Also piggybacking a PMIx meeting in order to reduce travel for people.

Overall dates: March 20-22, 2018 (**see below**)

* Open MPI
    * Tue, Mar 20: 9am-6pm
    * Wed, Mar 21: 9am-noon
    * Thu, Mar 22: 9am-noon
* PMIx
    * Thu, Mar 22: noon-6pm
    * Fri, Mar 23: 9am-noon
* ORTE
    * Wed, Mar 21: noon-6pm

# Dinner

* Tuesday:
  - 54th Street Restaurant & Drafthouse - https://goo.gl/maps/3wUBUfX5WVK2

# Location:

* [[IBM Dallas Innovation Center web site|https://www-304.ibm.com/partnerworld/wps/servlet/ContentHandler/isv_inv_tsp_iic_dallas_overview]]
    * Same facility as previous Open MPI face-to-face IBM/Dallas meetings
    * [Google Maps](https://www.google.com/maps/place/1177+S+Belt+Line+Rd,+Coppell,+TX+75019/@32.9287846,-97.002822,13.42z/data=!4m2!3m1!1s0x864c296f709543e3:0x966c0fc04fc6fb79)
    * Street address: 1177 South Beltline Road, Coppell, Texas 75019 USA
    * Enter on the East entrance (closest to Beltline Road)
        * An IBMer will escort you to Room A1010
        * Receptionist should have nametags for everyone.
        * Foreign Nationals welcome.
* Surrounding Hotels with Shuttle Service (re verified Feb, 2018):
   * These 3 hotels offer shuttles both to/from IBM site AND the DFW International Airport:
      * Sheraton Grand Hotel (972-929-8400) (5 mile shuttle) - 4440 West John W Carpenter Freeway, Irving, TX 75063, USA
      * Holiday Inn Express (972-929-4499) (3 mile shuttle) - 4550 West John W Carpenter Freeway, Irving, TX 75063, USA
      * Hampton Inn (972-471-5000) (3 mile shuttle) - 1750 TX-121, Grapevine, TX 76051, USA
   * https://www.mapcustomizer.com/map/IBM%20IIC%20and%20Hotels%20-%20Map2?utm_source=share&utm_medium=email
   * NOTE: Hotels in no particular order, we just stopped calling after we found 3 hotels with shuttle services for DFW and IBM site.

# Attendees

Add your name below if you plan to attend:

1. Ralph Castain (Intel)
1. Jeff Squyres (Cisco)
1. Geoff  Paulsen (IBM)
1. Josh Hursey (IBM)
1. Mark Allen (IBM)
1. George Bosilca (UTK)
1. Brice Goglin (Inria)
1. Howard Pritchard (LANL)
1. Shinji Sumimoto (Fujitsu)
1. Takahiro Kawashima (Fujitsu)
1. Matthew Dosanjh (Sandia National Laboratories)
1. Edgar Gabriel (UH)
1. Arm Patinyasakdikul (UTK)
1. Dong Zhong (UTK)
1. Josh Ladd (Mellanox) [Phone]
1. Brian Barrett (AWS)
1. Geoffroy Vallee (ORNL)
1. Xin Zhao (Mellanox)

# Remote attendance

Webex for joining remotely will be posted on the day of the meetings.

* Tuesday Webex: https://cisco.webex.com/ciscosales/j.php?MTID=ma0d9503e06fc21eba8c12ca52038f3e1, password SvHBAwEX 
* Wednesday Webex: https://cisco.webex.com/ciscosales/j.php?MTID=m5e1310acaa1187556032b17d55052243, password 8qqyFa39 

# Topics to discuss

## PMIx things

1. Deeper utilization of PMIx  
   Our integration strategy for PMIx so far has been just replacement - i.e., we made no code path or logic changes, but simply replaced RTE-related calls with their PMIx equivalent. Perhaps it is time to step back and take a fresh look at how we can exploit PMIx. For example, we engage in potentially multiple negotiating steps to determine a new communicator ID to ensure it is globally unique - could we instead utilize the PMIx_Connect function (which returns a globally unique nspace identifier)?   
   See https://github.com/open-mpi/ompi/issues/4542 for some initial thoughts.
1. [Backward compatibility concerns](https://www.mail-archive.com/devel@lists.open-mpi.org//msg20496.html)
   * Need to start testing cross-version support in both PMIx and OMPI
1. Ralph will give a presentation about all the new PMIx functionality (E.g., PMIx debuggers, etc.)
   * From https://github.com/open-mpi/ompi/pull/4854
   * new PMIx fabric support features

## Everything else

1. Improve Jenkins reliability
   * We have regular problems with the Jenkins testers yielding false positives (e.g., full disks). These failures sometimes occur during inconvenient times such as on weekends or USA holidays when people are not available to fix them. This leaves non-USA developers (and others working on their own time) with no recourse.
   * Could/should we provide a bot to repair identifiable problems?
   * training / documentation could help bring more to help.
   * Other options?
1. OSHMEM status.
   * Cost / benefit analysis of both sides: keeping OSHMEM in Open MPI distribution vs. separating it out to its own project.
1. MTT update - status of the Python based client, server, viewer.
   * Walkthrough of how to move from the Perl to Python client for Open MPI testing. (Howard?)
1. Dealing with long standing Issues
   * Create a new testcase?
   * Add a severity tag? - So many unassigned issues, adding a severity tag for issues community wants help with (even for core developers) would help new developers prioritize where to start.
     https://help.github.com/articles/helping-new-contributors-find-your-project-with-labels/
1. open Issue Round-up
1. old PR Round-up
1. Encourage people to use "unset" MCA params (vs. sentinel values).
1. How do we expose MCA params in component packages such as PMIx?
   * Do we need some kind of "registration" API that ompi_info can call to harvest them?
1. When using multiple MPI_COMM_DUPs simultaneously in multiple threads, we barf.
   * Can we call opal_progress() inside opal_progress?
   * See discussion on https://github.com/open-mpi/ompi/issues/2025, e.g., https://github.com/open-mpi/ompi/issues/2025#issuecomment-368938563.
1. MPI_Init Connectivity Map (IBM)
   * See https://github.com/open-mpi/ompi/issues/30
1. Fujitsu's status
   * Persistent collective operations
   * MTT run on SPARC
   * Other development status
1. Spark-MPI-TensorFlow (not Tuesday if possible)
   * Ralph will provide presentation describing what has been done, if interest
   * Initiate discussion on possible MPI Sessions role
1. Endpoint management (Ralph, Jeff, Howard)
   * How to handle multiple libraries/plugins creating libfabric endpoints when "instant on" provides single endpoint?
   * Can we define a single rendezvous connection point for each proc, and then exchange endpoint-specific info via that?
   * Does that require an endpoint manager plugin for OFI?
1. ORTE discussion
   * ThomasN wants to participate remotely via Webex (wed afternoon before 6pm ET works for me, but will follow crowd for other times) 
1. Re-evaluate compiler support for Open MPI v4.0.0 (drop older than gcc 5 support, etc)

## Done

1. Trivial: add github contributor guidelines
   * https://github.com/open-mpi/ompi/pull/4931
1. https://www.open-mpi.org/papers/ page:
   * Listing of academic papers gets sparse after 2007.
   * One possibility:
     * Remove listing of all academic papers from the main page (except the one seminal paper that we ask everyone to cite)
     * Keep the actual pages of all those papers, just in case there are links to them elsewhere
     * Only list BOF slides / OMPI-project-specific pages
   * ...other suggestions?
1. Memkind mpool component needs a maintainer - the APIs being called in it have been deprecated.  
   * LANL will maintain this.  Howard's currently working on a simplified variant.  
   * Is it really deprecated?  There's a Jan 2018 release listed in http://memkind.github.io/memkind/
1. One sided / osc_rdma updates
   * https://github.com/open-mpi/ompi/pull/4918
   * https://github.com/open-mpi/ompi/pull/4919
   * Nathan will unexpectedly *not* be at the meeting.  He requests a 30 minute heads-up before we discuss this so that he can join remotely.
1. More Jenkins testing:
   * Absoft running in EC2
       * Have license -- will install when possible.
   * ??NAG running in EC2??
       * No reply since March 5; NAG probably not interested.
1. Webpage updates
   * What needs updates, what is good enough, lets take on some of the work.
1. MPIR deprecation warning
   * Add to NEWS?
   * Output when attached?
   * Replaced 
1. What to do about unsupported platforms (e.g., in the context of POWER 7/BE)
   * Alastair Mc. made some good points about just letting "unsupported" platforms build and let people know **THIS IS UNSUPPORTED!**: https://github.com/open-mpi/ompi/issues/4349#issuecomment-364382688
   * E.g., should we re-enable POWER BE under this nomenclature?  We don't *know* that it's broken -- we just know that we disabled it in v2.0.x and v2.1.x... for some reason.
1. HWLOC
   * inventory collection - get GIDs etc?
   * upgrade to v2.0 planning
   * maintain internal?
1. libevent replacement
   * remove embedded?
1. Software-based performance counters (touches a lot of code) (not Tuesday if possible)
   * https://github.com/open-mpi/ompi/pull/4885
   * IBM: What's the compiler segv?
1. PMIx integration
   * leave the embedded version and the version-specific external components
   * two options for build
      * build all external components against a single external libpmix, with each component configure checking for minimal level
      * build each external component against an external libpmix of corresponding version
   * each component runtime checks for version
      * prioritize components so that component for highest supported version gets selected
      * if internal matches best external, take external
1. Now that PMIx is a stable, standalone project, is it time to talk about separating MCA into a separate library again?  (this is a shade different than making OPAL a standalone library)  Yes, there are many challenges with this.  ...but is it time to figure them out?
   * The MCA base code is tightly coupled to the rest of OPAL - it uses lists, atomics, etc.
   * PMIx cannot link against OPAL for political reasons, so this is a non-starter
1. Check padding on MPI predefined objects to ensure adequate room for lifetime of 4.0
1. Envar version of allow-run-as-root for container folks who keep complaining about it?
   * See https://github.com/open-mpi/ompi/issues/4451
   * NO - please run as non-root
1. Default binding policy considering [#4799](https://github.com/open-mpi/ompi/issues/4799).
   * Answered on ticket and closed - concluded that current default bindings are the correct ones for OMPI