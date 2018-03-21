# Open MPI Developer's Face-to-Face Meeting - March 2018

## Schedule 
* Overall dates: March 20-22, 2018 (**see below**)
* Open MPI
    * Tue, Mar 20: 9am-6pm
    * Wed, Mar 21: 9am-noon
    * Thu, Mar 22: 9am-noon
* PMIx
    * Thu, Mar 22: noon-6pm
    * Fri, Mar 23: 9am-noon
* ORTE
    * Wed, Mar 21: noon-6pm

# Attendees

Add your name below if you plan to attend:
* Tuesday
1. Geoff  Paulsen (IBM)
1. Josh Hursey (IBM)
1. Brice Goglin (Inria)
1. Howard Pritchard (LANL)
1. Shinji Sumimoto (Fujitsu)
1. Takahiro Kawashima (Fujitsu)
1. Brian Barrett (AWS)
1. Xin Zhao (Mellanox)
1. Ralph Castain (Intel)
1. Jeff Squyres (Cisco)
1. Mark Allen (IBM)
---
1. George Bosilca (UTK)
1. Matthew Dosanjh (Sandia National Laboratories)
1. Edgar Gabriel (UH)
1. Arm Patinyasakdikul (UTK)
1. Dong Zhong (UTK)
---
1. Josh Ladd (Mellanox) [Phone]

1. Geoffroy Vallee (ORNL)


# Remote attendance

Webex for joining remotely will be posted on the day of the meetings.

Tuesday Webex: https://cisco.webex.com/ciscosales/j.php?MTID=ma0d9503e06fc21eba8c12ca52038f3e1, password SvHBAwEX 

# Topics to discuss

## PMIx things

1. Deeper utilization of PMIx  
   Our integration strategy for PMIx so far has been just replacement - i.e., we made no code path or logic changes, but simply replaced RTE-related calls with their PMIx equivalent. Perhaps it is time to step back and take a fresh look at how we can exploit PMIx. For example, we engage in potentially multiple negotiating steps to determine a new communicator ID to ensure it is globally unique - could we instead utilize the PMIx_Connect function (which returns a globally unique nspace identifier)?   
   See https://github.com/open-mpi/ompi/issues/4542 for some initial thoughts.
1. Now that PMIx is a stable, standalone project, is it time to talk about separating MCA into a separate library again?  (this is a shade different than making OPAL a standalone library)  Yes, there are many challenges with this.  ...but is it time to figure them out?
   * The MCA base code is tightly coupled to the rest of OPAL - it uses lists, atomics, etc.
   * PMIx cannot link against OPAL for political reasons, so this is a non-starter
1. [Backward compatibility concerns](https://www.mail-archive.com/devel@lists.open-mpi.org//msg20496.html)
   * Need to start testing cross-version support in both PMIx and OMPI
1. Ralph will give a presentation about all the new PMIx functionality (E.g., PMIx debuggers, etc.)
   * From https://github.com/open-mpi/ompi/pull/4854
   * new PMIx fabric support features
   * Presentation is here: https://pmix.org/wp-content/uploads/2018/03/PMIxF2F.pptx
1. PMIx integration
   * remove embedded?
   * forward-version compatibility in components to support packagers
       * https://github.com/open-mpi/ompi/issues/4072#issuecomment-373746869
       * Steps reqd:
          * Consolidate to one external component
          * Remove check for version in external component's configure.m4
          * Use #if to exclude APIs that are not supported by given PMIx version
          * Further use #if to handle API break in v1.1 series, if desired
       * May need a static framework / libtool magic to prevent orte linking directly to extrnal PMIx.
       * very late in v2.x lifecycle.
   * Either go with the approach where we supply multiple external components, and then try them in version order from highest to lowest... and the higher version external components will just fail.
      * may need show-load-warning mca parame to prevent lots of runtime warnings when running with older components. 
      * Need to see if we can compile all 3 libevent external components against 1 libpmix, or if we need 3 different libpmixs to compile all 3 libpmixs.
      * Can specify which version of pmix external component to use by setting an mca parameter.

## Everything else

1. HWLOC
   * upgrade to v2.0 planning
      * Probably need to skip hwloc v2.0 support until Open MPI v4.0
      * Dont want to change default from internal to external for v3.1.x or change internal component, but would be open to a new external hwloc component that supports the v2.0.x hwloc.
   * ACTION:
      * Ralph and Brice will meet to discuss issues of getting v3.1.x and master to work with hwloc external. 
      * Jeff will add configury for v2.x to disable hwloc v2.0.0 and Brice will do configury to prevent v3.0.x from working with hwloc v2.0.x
      * IBM and Intel interested in testing hwloc v2.0.x with open mpi v3.1.x and v4.0
   * ACTION:  For components that have internal components (hwloc, libevent, etc)... 
      * If search and FIND an external component, we will compare versions with the internal.
      * If the external that was found (again without --with-foo specified) was OLDER than the
        internal, we'll die in configure with a message saying they should specify if they want that older external or the internal explicitly.
      * If the external and internal are THE SAME, then prefer external.
   * ACTION: Ralph and Brice will talk to get Open MPI master (pre v4.0) to work with hwloc v2.0.x
1. github contributor guidelines - Contribution Guidelines.  If anyone cares, comment.
   * https://github.com/open-mpi/ompi/pull/4931
   * Action: please review and comment.
1. Memkind mpool component needs a maintainer - the APIs being called in it have been deprecated.  
   * LANL will maintain this.  Howard's currently working on a simplified variant.  
   * Is it really deprecated?  There's a Jan 2018 release listed in http://memkind.github.io/memkind/
   * Not correct, what changed is in memkind was using a partition thing, and instead we need to work with kind API.
      * This made memkind deprecated.  The idea of using something that was depricated isn't smart. 
   * Action: Need to move away from deprecated API usage.
   * Howard agreed to maintain memkind.
1. https://www.open-mpi.org/papers/ page:
   * Listing of academic papers gets sparse after 2007.
     * Agreed to Keep the actual pages of all those papers, just in case there are links to them elsewhere
     * Only list BOF slides / OMPI-project-specific pages
   * project specific pages.
   * ACTION rename papers to presentations
   * Some of these can not be blind, such as 
   * Jeff will take action
1. One sided / osc_rdma updates
   * https://github.com/open-mpi/ompi/pull/4918 
      * already updated and in master.  Dealing with some issues with OSC + MT.
      * Large accumulates were having problems.  Sometimes single threaded would get hit also.
      * IBM OSC + MT now runs clean 
      * Large patch, release managers needs to see if they're okay with that.
      * Severaly tested over last 3 months.
      * Nathan should file PRs to v3.1.x and v3.0.x  - Similar enough to master, should apply cleanly.
   * https://github.com/open-mpi/ompi/pull/4919 - BTL_UCT
      * UCX + OSC - UCX (used UCT which is UCX lower level BTL like) (UCP is higher level) 
      * Problem, to get good performance, have to create multiple low level UCT compoents, but those get bound to resources.
      * When One sided operations come in, it will farm those out.
      * binds threads to devices using C11.
      * This is a new BTL, ONLY for OSC - if BTL_Send is not set, it totally ignores it for 2sided.
      * LLNL will be owner of this OSC BTL - Want to check with Mellanox.
      * Mellanox would like to see multithreading benchmark to further optimize UCX further.
      * Arm (UTK) - Should get built in automatically, but didn't see it in ompi_info.
      * Is it better to have seperate 1sided and 2sided BTLs?   Better to keep them together.
1. When should we branch v4.0?
   * New Features coming in for v4.0:
      1. Better Multithreading (UTK) - what's the scope?
      1. In OB1 PML, normal OMP parallel Sections.  Improved for injection and extraction rates.
      1. Implications for other PMLs.  Very OB1 specific.  Maybe a little bit in progress.
      1. still working on (Half ready)
      1. PMIx debugger-support (PMIx v3.0 this summer?)
      1. hwloc v2.0.x
          * We need a small amount of configure work in v3.x to print that Open MPI v3.x and earlier won't work with hwloc v2.0.x and newer.
   * ULFM (UTK) own new MPIX functions.  Most is in MPIX, but some in PML.
   * George has test suite they could add to MTT.
   * ready now, but no PR yet.
   * SPC - Software Performance Counters (looks good)
   * Where are we on next MPI Forum?
      1. Some hope for an MPI v3.2  Don't wait for this.
   * Understand PMIx implications before branch for v4.0
   * Decide if we're going to continue to embed hwloc and libevent?
   * -prot and -entry (maybe?)
   * OSHMEM 1.4 - Mellanox
   * Discussing mid-july branch
   * Push the branch date BACK so that once we branch, NO more features.
   * Nice to have firm branch date so feature writers can plan.
1. libevent replacement
   * remove embedded?
   * What needs to happen to upgrade to latest libeven?
      * Open MPI requires a thread safe libevent, and if you read docs, then you see it's only thread safe if you used different contexts (useless for us).
      * Nathan did work to make the APIs we care about thread event.
      * But to upgrate to latest libevent, someone needs to redo this work and repackage for Open MPI.
   * libev is long term approach because it's much simpler and only includes about what we need.
      * If we go libev route, we may need to fork and embed a version of it.
      * performance of libev seems advantagous only at many many file descriptors, but we dont care about that case.
   * Cent-OS doesn't have latest libevent.
   * RHEL 7.4 is 2.0.24
   * CONCLUSION - going same route as hwloc is the Answer.  
   * But who would do the work to upgrate to latest libevent.  possibly backporting to Open MPI v3.1.1
   * Some runtime issues with OMPI v1.8.6 and 1.8.8 using libevent 2.1.8, actually issue in PMIx I/O forwarding on master and not an issue.
      * talking about backporting to OMPI v2.0 series.
      * Should be good in v3.x series.
   * ACTION: Jeff will build external libevent v2.1.8
   * If testing goes well, ONLY update configury to require libeven v2.1.8 or internal (which we won't rev).

1. OSHMEM status.
   * If there are major rev in one OSHMEM API or MPI API.  Problem we're fighting with.is confusing users about major revs that are only major for one API and not the other.
   * Does OSHMEM still need to be piggybacking on Open MPI?
   * There are libraries that run OSHMEM and other libraries that run on top of MPI, and both are used in the same application.
   * We as a community has decided that we have that (but only have that for UCX).
   * Challange is that users are conservative, and don't want to upgrate to next major release.
   * We could choose to NOT drive the Open MPI version number based on OSHMEM, only base it on MPI version number.
   * You can mix OSHMEM and MPI and have totally different implementation.
   * If you don't share the same opal it won't work.
   * These would both depend on opal.
   * Can easly rename symbols with one line change in configure.ac
   * Has alwasy been weird that Open MPI contains OSHMEM.
   * Because of OSHMEM we get installed onto machines 
   * Frustrating for release managers to manage the OSHMEM stuff, especially when we are Open MPI.
   * Various community members 
   * What's common:
      * Orte and direct launch (ess)
      * OPAL
      * PMIx has MPI-RTE to replace ess (better for OSHMEM).
      * Ah... A lot of Fortran stuff, OMPI datatypes, a lot of MPI stuff.
   * Ralph's proposing an easy way to do this would be to have OSHMEM be a fork of Open MPI that has OSHMEM  and then have OSHMEM fork can pull when they're ready.
   * Lets make a cost/benifit analysis.
   * Like to see this move forward.  Tomorrow March 21st Morning we'll talk tomorrow morning.
   * One idea would be to put a deadline of July (v4.0 branch) to conclude, if we don't conclude this by then we could remove OSHMEM from Open MPI.   Decided to NOT yet do this, but just discuss further tomorrow when josh Ladd is online.
1. Webpage updates
   * Jeff will work on ompi-www Issue 28 and 35.
   * What needs updates on the FAQ?  Home grown HTML.  It'd be nice if the FAQ engine did something better.  Replacing it with better FAQ system.  A better system to "show me the FAQ for version X.Y" would be awesome.
   * Geoff Paulsen signs up to create issue describing what's out of date, etc.
1. What to do about unsupported platforms (e.g., in the context of POWER 7/BE)
   * Alastair Mc. made some good points about just letting "unsupported" platforms build and let people know **THIS IS UNSUPPORTED!**: https://github.com/open-mpi/ompi/issues/4349
   * E.g., should we re-enable POWER BE under this nomenclature?  We don't *know* that it's broken -- we just know that we disabled it in v2.0.x and v2.1.x... for some reason.
   * We are STRONG about not wanting silent data corruption, and issues with atomics can lend toward silent data corruption.
   * We did a bad job of commit message saying why we disabled a platform.
   * We didn't communicate to users and maintainers well.  We need to do better job talking to maintainers.
   * We'll create a new communication channel to allow for some discussion about changing the packaging
      * possibly disabling platform, imbedding libraries, switching to external packaging by default.
      * encourage redistributors to subscribe and comment.
   * Second part of the question:
      * Can you NOT disable, Unsupported platforms.
      * We list the platforms we test, and say support.
      * Brian will add to issue something to the NEWS
   * Issue 4563 - Jeff will list this in the FAQ of places for redistributors to join.
      * developers should join this list too.
1. Software-based performance counters
   * Expose some of the iternal perforance issues to Tools.  Either go the way that MPI T is going, or go the way PAPI is going (SDC - software definced counters).
      * A whole list of counters.  A number of things (out of sequences, time matching, etc).
      * high water mark, how long is the queue at certain points, how many out of sequence messages.
   * https://github.com/open-mpi/ompi/pull/4885
   * IBM: What's the compiler segv?
====
1. Improve Jenkins reliability
   * We have regular problems with the Jenkins testers yielding false positives (e.g., full disks). These failures sometimes occur during inconvenient times such as on weekends or USA holidays when people are not available to fix them. This leaves non-USA developers (and others working on their own time) with no recourse.
   * Could/should we provide a bot to repair identifiable problems?
   * training / documentation could help bring more to help.
   * Other options?
1. More Jenkins testing:
   * Absoft running in EC2
       * Have license -- will install when possible.
   * ??NAG running in EC2??
       * No reply since March 5; NAG probably not interested.
1. MTT update - status of the Python based client, server, viewer.
   * Walkthrough of how to move from the Perl to Python client for Open MPI testing. (Howard?)
1. Dealing with long standing Issues
   * Create a new testcase?
   * Add a severity tag? - So many unassigned issues, adding a severity tag for issues community wants help with (even for core developers) would help new developers prioritize where to start.
     https://help.github.com/articles/helping-new-contributors-find-your-project-with-labels/
1. open Issue Round-up
1. old PR Round-up
1. Encourage people to use "unset" MCA params (vs. sentinel values).
1. Default binding policy considering [#4799](https://github.com/open-mpi/ompi/issues/4799).
   * Answered on ticket and closed - concluded that current default bindings are the correct ones for OMPI
1. MPIR deprecation warning
   * Add to NEWS?
   * Output when attached?
   * Replaced 
1. What to do about unsupported platforms (e.g., in the context of POWER 7/BE)
   * Alastair Mc. made some good points about just letting "unsupported" platforms build and let people know **THIS IS UNSUPPORTED!**: https://github.com/open-mpi/ompi/issues/4349#issuecomment-364382688
   * E.g., should we re-enable POWER BE under this nomenclature?  We don't *know* that it's broken -- we just know that we disabled it in v2.0.x and v2.1.x... for some reason.
1. How do we expose MCA params in component packages such as PMIx?
   * Do we need some kind of "registration" API that ompi_info can call to harvest them?
1. When using multiple MPI_COMM_DUPs simultaneously in multiple threads, we barf.
   * Can we call opal_progress() inside opal_progress?
   * See discussion on https://github.com/open-mpi/ompi/issues/2025, e.g., https://github.com/open-mpi/ompi/issues/2025#issuecomment-368938563.
1. Envar version of allow-run-as-root for container folks who keep complaining about it?
   * See https://github.com/open-mpi/ompi/issues/4451
   * NO - please run as non-root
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
1. Check padding on MPI predefined objects to ensure adequate room for lifetime of 4.0

1. Jenkins reliability:
   * AWS instances get re-created all the time.  Disk full and what not are not much of an issue there.
   * Mellanox has random failures (disk full, UCX problems, etc.).
   * IBM drops offline sometimes -- they get no warnings when this will happen.
   * Jenkins can't easily handle "error" cases (e.g., IBM offline).  Don't know how to make that better.
   * Have seen some github failures recently:
     * On the required email checks, PHP is claiming it didn't get a full JSON blob.
     * We should start logging what is missing and sending some kind of alert (e.g., email).
     * These two CI tests need to be made more reliable, since they are required checks.
   * What about the weekend / holiday scenarios (i.e., something went wrong and someone can't look at it for days)
   * We don't know how to balance: I have something to merge, but someone can't fix CI for days
   * Should we add a "Failed CI" tag?  It would *help*, but it doesn't necessarily make anything fundamentally better.
   * We don't really have better answers here.  😦 
1. Status of coll/sm component
   * George indicates that this component *might* be working, but it remains relatively untested and probably shouldn't be used
   * If the folks asking about it do test it, we would like them to let us know if it works and/or any patches it required