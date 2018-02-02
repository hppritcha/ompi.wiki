# Open MPI Developer's Face-to-Face Meeting

* March 20-22, 2018
    * Open MPI: Tue, Mar 20: 9am-6pm
    * Open MPI: Wed, Mar 21: 9am-6pm
    * Open MPI: Thu, Mar 21: 9am-noon
    * PMIx: Thu, Mar 21: noon-6pm
    * ORTE: ...?... (still negotiating)

# Location:

* In order to co-locate with a PMIx meeting and minimize overall travel, we decided on Dallas.
* [[IBM Dallas Innovation Center web site|https://www-304.ibm.com/partnerworld/wps/servlet/ContentHandler/isv_inv_tsp_iic_dallas_overview]]
   * Same facility as previous Open MPI face-to-face IBM/Dallas meetings
   * [Google Maps](https://www.google.com/maps/place/1177+S+Belt+Line+Rd,+Coppell,+TX+75019/@32.9287846,-97.002822,13.42z/data=!4m2!3m1!1s0x864c296f709543e3:0x966c0fc04fc6fb79)
   * Street address: 1177 South Beltline Road, Coppell, Texas 75019 USA
   * Enter on the East entrance (closest to Beltline Road)
      * **Hollerith Room** - On left after you walk in.  (Now All 3 days, in the same room!)
      * Receptionist should have nametags for everyone.
      * Foreign Nationals welcome.
      * No need to escort visitors in this area.


* IBM, Dallas (IBM in Coppell, TX Room A1010).
  * Some preference for Dallas to piggy-back a PMIx face to face as well.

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

# Topics to discuss

1. https://www.open-mpi.org/papers/ page:
   * Listing of academic papers gets sparse after 2007.
   * One possibility:
     * Remove listing of all academic papers from the main page (except the one seminal paper that we ask everyone to cite)
     * Keep the actual pages of all those papers, just in case there are links to them elsewhere
     * Only list BOF slides / OMPI-project-specific pages
   * ...other suggestions?
1. Memkind mpool component needs a maintainer - the APIs being called in it have been deprecated
1. Deeper utilization of PMIx  
   Our integration strategy for PMIx so far has been just replacement - i.e., we made no code path or logic changes, but simply replaced RTE-related calls with their PMIx equivalent. Perhaps it is time to step back and take a fresh look at how we can exploit PMIx. For example, we engage in potentially multiple negotiating steps to determine a new communicator ID to ensure it is globally unique - could we instead utilize the PMIx_Connect function (which returns a globally unique nspace identifier)?   
   See https://github.com/open-mpi/ompi/issues/4542 for some initial thoughts.
1. Improve Jenkins reliability
   * We have regular problems with the Jenkins testers yielding false positives (e.g., full disks). These failures sometimes occur during inconvenient times such as on weekends or USA holidays when people are not available to fix them. This leaves non-USA developers (and others working on their own time) with no recourse.
   * Could/should we provide a bot to repair identifiable problems?
   * Other options?
1. Dealing with long standing Issues
   * Create a new testcase?
   * Add a severity tag?  - So many unassigned issues, adding a severity tag for issues community wants help with (even for core developers) would help new developers prioritize where to start.
     https://help.github.com/articles/helping-new-contributors-find-your-project-with-labels/
1. Now that PMIx is a stable, standalone project, is it time to talk about separating MCA into a separate library again?  (this is a shade different than making OPAL a standalone library)  Yes, there are many challenges with this.  ...but is it time to figure them out?
1. OSHMEM status.
1. Webpage updates
   * What needs updates, what is good enough, lets take on some of the work.
1. open Issue Round-up
1. old PR Round-up
1. Encourage people to use "unset" MCA params (vs. sentinel values).