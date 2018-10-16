# Open MPI fall/winter 2018 developer meeting

(yes, the "2018 09" title on this wiki page is a bit of a lie -- cope)

* 9am, Tuesday, Oct 16, 2018 - noonish Thursday, Oct 18, 2018.
* Cisco buildings 2 and 3 (right next to each other), San Jose, CA, USA.
  * Tuesday: [Cisco building 2](https://goo.gl/maps/QrU1PrSaHVp) (Google Maps link)
    * ***NOTE 1:*** The Tuesday meeting is immediately after the weekly Webex.  You're welcome to show up after 7:30am US Pacific to be in the Cisco conference room for the weekly Webex.
    * ***NOTE 2:*** There is no Lobby Ambassador in Cisco building 2.  You need to iMessage or SMS text Jeff Squyres, and I'll come escort you to the meeting room.
  * Wednesday, Thursday: [Cisco building 3](https://goo.gl/maps/A16GYM1K9Ap) (Google Maps link)
    * There is a Lobby Ambassador in Cisco building 3; they will alert me when you arrive (but iMessaging or SMS texting me wouldn't hurt, either).

# Attendees

Please put your name on this list if you plan to attend any/all of the meeting so that Jeff can register you for a Cisco guest badge+wifi.

1. Jeff Squyres, Cisco
1. Andrew Friedley, Intel
1. Geoff Paulsen, IBM
1. Howard Pritchard, LANL
1. Edgar Gabriel, UH
1. Shinji Sumimoto, Fujitsu
1. Thomas Naughton, ORNL
1. Matias Cabral, Intel (16th only)
1. Neil Spruit , Intel (16th only)
1. Brian Barrett, Amazon (16th only)
1. Akshay Venkatesh, NVIDIA
1. Xin Zhao, Mellanox
1. Artem Polyakov, Mellanox
1. George Bosilca, UTK
1. Arm Thananon Patinyasakdikul, UTK

# Agenda items

## Tues Oct 16 (to accommodate limited availability)

## OFI (Libfabric):
* Intel presenting some slides on OFI MTL
    * (pronounced _Oh_Ef_Eye_, or _Ooh_Fee_, or _Oh_Fie_)
    * Added support for remote CQ data.
        * Not all providers support remote CQ data.
    * Affects MPI_Send/Isend/Irecv/Recv/Improbe/Iprobe
        * Now conditionals in there.
    * Scalable endpoints support in OFI MTL
    * Registering specialized communication functions based on provider capabilities 
    * m4 generated C code to avoid code duplication?
    * Discussion: OFI components to set their priority based on the provider found. 
    * OFI Common module creation.
* Conversation:
    * Libfabric has to improve:  The idea that all libfabric providers don't support all features is bad for libfabric users of the interface.
    * Libfabric should better set expectations of what's needed.
    * This is still useful feature, but libfabric api needs to be better.
* slide 5 and 6: 
    * Possible Solutions to generate provider specific implementation.
    * CPP Macros multiplies quickly via many arguments.  Very fragile
    * Expand m4 configuration step.
* Converstaion:
* Today, don't require m4 to BUILD Open MPI, just to make dist.
    * Version of m4 is also an issue....
    * Suggestion, don't generate this C code at make time, but generate
      ALL C files at Make dist time, and only compile some of them at
      build time.
    * Make dist time also has perl and python.
    * No fallback to build slowly.
    * Will make ALL of the providers at make dist time, and will setup
      function pointers at runtime.
    * Jeff _jokingly_ suggested that they could implement it with Patcher
      to get rid of function pointer indirection once the provider is
      known.
* Providers would implement these pieces themselves.
* TCP / Sockets reference may need an owner.
* Does it make sense to NOW change OFI from an MTL to a PML?
    * Mellanox first did MTL, but then switched to PML.
    * Intel made CM better, so difference is now much smaller.
    * Intel thinks about 100 ns penalty from MTL rather than PML.
        * Benchmarking this is important, because much of CM layer
          would just need to push some of this functionality down to PML.
    * Most are okay if it's an MTL or a PML, but don't want extra work.
    * A resource issue now.

## Scalable Endpoints - OFI SEPs
* Expose hardware resources through libfabric APIs.
* Thread -> ctx assignment.
* This feature enables exclusive transmit/receive contexts per MPI Comm.
    * Assume each thread has a paired thread for each rank in Comm.
    * Contexts are shared when run out of hardware limit.
    * Code currently in github branch: https://github.com/aravindksg/ompi/tree/ofi_sep
* OFI MTL by communicator ID.
    * Ongoing work to add "on first access"
* OFI BTL on first access (or round robin)
    * TLS used to save OFI context used by specific thread (round robin without TLS)
    * Forces own progress once an empirically set threshold exceeeds.
* Both of the above only makes sense with multi-threaded opal_progress
    * ARM has slides and will talk about this later today.
* Thread grouping
* OFI MTL Benchmarked with IMB-MT (available with Intel MPI 2019 Tech
  Preview)
* OFI BTL Benchmarked different usage with ARM's "Pairwise RMA" benchmark
    on thannon 's github fork
    * Each thread running on it's own MPI Communicator.
    * Open MPI has lots of thread unsafe code components.  Could flag at
      runtime if opal_progress is thread safe or not (and either funnel
      or not).
    * ARM will discuss.
* What are assumptions about endpoints?  Are all connectionless.  Any
  Endpoint can talk to any endpoint.
* Only broadcast one endpoint, but address relative contexts
* Problems (slide 14)
    * Multiple OFI components "may" inefficiently use resources.
    * Today without addressing Issue 5599, BTLs are always initialized
    * Suggestion: Portals library does this, look at vector addring.
* Dicsussions about packaging, how to get instances to share common
  data structures.  OFI Common module.
    * Different policies for resource sharing: EP, CQ, AV.
        * policies will be "share endpoints", or each component create
          their own.
* OFI Components Dynamic Priority (slide 16)  Issue 5794 - MTL will
  discard default currently known "slow" providers.

## TCP on master right now.
* Cisco and amazon are seeing tests fail "socket closed"
* A patch about a month ago started treating a socket close as a
  hard error and aborting the job.
* Just need to apply one of two patches.
    1. One back off the hard error in shutdown condition.
    1. Just revert the patch that broke everything.
    *. As a community we should do one or the other.  But this just
       hides the real problem.
* TCP patch just exposed a bigger problem.  
    * TCP BTL doesn't have a connection and handshake.
    * Second PML calls abort, but during finalize perhaps it shouldn't
      abort.
    * PML should know about it's BTLs going away.
    * No longer a fence in Finalize.
* We all agree that we should apply the same logic everywhere
    * If a commit breaks master, we should revert it, or disable it
    * Doesn't shut the door to better fix / redesign later.

# Lunch

## Multi-threaded OPAL Progress  
* Arm presented some graph about ideas around multi-threaded   
  opal_progress()
* Old design still capped at single thread.
   * luck based performance (threads are undeterministic)
   * Current design performs well in oversubscribed case.
* proposed design would be to move thread protection down to
  component level.
  * let every thread call opal_progress() to get the benefit of threads.
  * can have some thread go through progress, and can have some in
    thread pool to do tasks.
* 1024 bytes +35% injection rate (shines at small msg, why not 1byte)
* What can be taskify?
  * Matching
  * Pack, unpack
  * Anything that does not need to be in critical section.
* Downsides
  * Task creation overhead.
  * If only one thread waiting, more overhead/latency
* What we need from components:
  * They have to be thread safe (or disqualify with THREAD_MULTIPLE)
* Components should not use lock in component_progress()
  * For those not safe, can just use trylock instead.
  * Using lock
* Out of sequence impact
  * receiving 
  * MPI has a way to tell MPI not to enforce ordering
     * Once you go multi-threaded, most of the time is then spent
       ordering.
     * can get 100% speed up if app doesn't need ordering (app handles
       tags themselves).
     * RDMA (bigger than FIFO), stalls pipelines, really bad.
* MADNESS performance (C++, bad mem management)
   * 5 times slower on openib btl
  * RDMA path lose a lot of performance because of out of order seq.
* We need to better educate users to use multiple communicators.
  * Is this because of Communicator lock contention or seperate match space?
     * Both.
* What do we do today?
  * btl modules needs lock to protect it's progress.
* All agree that mt_opal_progress makes sense, in hopes to get better
  injection rate.
  * Looking for proposal on 'core' locking around btl progress functions.
* What about the single threaded?
  * Will affect, but should be a single thread through a trylock (~0)
  * With this functionality, single thread can easily have multiple
    progress threads.
* WORK Phases:
  1. mca param # threads allowed in opal_progress, default: 1
    * Also means changing opal_progress() to be multi-threaded.
    * ARM will PR
  1. Arm provides recommendation(s)
  1. maintainers update components w giant trylock().
     * Any component that registers a progress function needs this
       trylock()
     * libnbc as well?  (libnbc already does this sort of)
     * Everyone should do this, should be very simple.
  1. maintainers update components to make use of multiple contexts.
  1. Argue about default of mca param > 1
* End Goal:
  * If components want to take advantage of multi-threaded progress,
    they can do a bit more work (3 lines)
  * Make 

## 5599 - BML initialization
  * Conclusion, there's not a great solution for NOT initializing the
    BTLs because of one-sided.
      * If we did this we need an answer for what BTL to use when we
        get there.  Right now only portal UCX have an answer for that.
  * Also not a straightforward way for multiple components to have
    OFI have one endpoint be shared across multiple components.
    * Ralph says we DO have a way to Allow the OFI MTL component to
      let the OFI BTL component know the other is using a certain
      resource.
      Could set a PMIx event that the other could catch.
  * either extent libfabric / libpsm2, or write a common component
    between ompi and opal.





=====
* PR 5241: Add MCA param for multithread opal_progress() (George, Arm)
  * https://github.com/open-mpi/ompi/pull/5241
* Multithreading stuff (George, Arm)
* r2 / BTLs are initialized even when they are not used (Jeff)
  * https://github.com/open-mpi/ompi/issues/5599

# To Be Scheduled
* [4.0.x status / roadmap](https://github.com/open-mpi/ompi/wiki/4.0.x-FeatureList)
* [5.0.x roadmap](https://github.com/open-mpi/ompi/wiki/5.0.x-FeatureList)
* PMIx Roadmap
  * Review of v3 and v4 features
  * Outline changes in OMPI required to support them
  * Outline changes for minimizing footprint (modex pointers instead of copies)
  * Decide which features OMPI wants to use
* PMIx as "first class" citizen?
  * Shall we remove the OPAL pmix framework and directly call PMIx functions?
    * Require all with non-PMIx environments to provide a plugin that implements PMIx functions with their non-PMIx library
    * In other words, invert the current approach that abstracted all PMIx-related interfaces
* ORTE support model
  * See https://docs.google.com/document/d/1VwqUVAhkeJt7PmaQCBQpUXBYdy9Elg5m-TBzY-6lLQY/edit
  * Should we remove ORTE from the Open MPI repo and make it a separate project?
  * How do we resolve the "one package" philosophy we have embraced from day one?
* Should we publish Open MPI release tarballs to https://github.com/open-mpi/ompi/releases?
  * Per https://github.com/open-mpi/ompi/issues/5604, I posted a bunch of "Official releases aren't here..." on the github releases page.
* Mail service (mailman, etc.) discussion - here are the lists we could consolidate down to:
  * OMPI core
  * OMPI devel/packagers
  * OMPI users/announce
  * OMPI commits
  * HWLOC commits
  * HWLOC devel/users/announce
  * MTT users/devel
  * Do we want to move to a commercial hosting site? Would cost about $21/month, or about $250/year
    * https://www.mailmanhost.com/pricing/
  * Additionally: The Mail Archive is going through some changes.  Unclear yet as to whether this will impact us or not
    * https://www.mail-archive.com/gossip@mail-archive.com/msg01586.html
  * As of 4 Sep 2018, Open MPI has $575 in our account at SPI.
* public ompi-tests repository for easier sharing of testsuites among collaborators (Edgar)
* Remove orte-dvm and redirect users to PRRTE? (Ralph)
* Ralph+Jeff: discuss PMIx compatibility issues and how to communicate them
  * https://pmix.org/support/faq/how-does-pmix-work-with-containers/ addresses (some of) PMIx-to-PMIx compatibility issues.
  * But what about OMPI to PMIx compatibility?
  * And what about RM to PMIx compatibility?
  * How do we convey what this multi-dimensional variable space means to users in terms of delivered MPI features?
  * Case in point: https://github.com/open-mpi/ompi/issues/5260#issuecomment-421407400 (OMPI v3.0.x used with external PMIx 1.2.5, which resulted in some OMPI features not working).
* Discuss memory utilization/scalability (ThomasN)
* TCP bric-a-brac:
  * Discuss [TCP multilink support](https://github.com/open-mpi/ompi-www/pull/23). What is possible, what we want to do and how can we do it.
  * Discuss [TCP multiple IP on the same interface](https://github.com/open-mpi/ompi/issues/5815). What we want to do, and how we plan to do it.
  * [TCP BTL progress thread](https://github.com/open-mpi/ompi/issues/5902).  Does 1 IP interface vs. >1 IP interface matter?
* Debugger transition from MPIR to PMIx
  * How to orchestrate it?
* ABI-changing commit on master (after v4.0.x branch) which will affect future v5.0.x branch: https://github.com/open-mpi/ompi/commit/11ab621555876e3f116d65f954a6fe184ff9d522.
  * Do we want to keep it?  It's a minor update / could easily be deferred.
* Nathan/Brian: Vader bug cleanups
  * Want to strengthen the recent vader fixes to be fully bulletproof
* Need vendors to reply to their issues on the github issue tracker
* Mellanox/Xin: Performance optimization on OMPI/OSC/UCX multithreading
* Should we limit the number of C compilers that can be used to compile the OMPI core (e.g., limit the amount of assembly/atomic stuff we need to support).
  * E.g., PGI doesn't give us the guarantees we need
  * Probably need to add some extra wrapper glue: e.g., compile OMPI core with C compiler X and use C compiler Y in `mpicc`.
    * Are there any implications for Fortran?  Probably not, but Jeff worries that there may be some assumption(s) about LDFLAGS/LIBS (and/or other things?) such that: "if it works for the C compiler, it works for the Fortran compiler".
* Fujitsu's status
  * Fujitsu MPI for Post-K Computer
  * Development Status in Fujitsu
  * QA Activity in Fujitsu
* openib: persistent error reported by multiple users
  * https://github.com/open-mpi/ompi/issues/5914
  * Feels like this should be easy to fix...?
