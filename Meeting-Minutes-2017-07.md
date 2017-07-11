Face to Face - July 11, 2017

1. First starting off with normal weekly
* v1.10 - lets move this to unsupported.
   * stop making nightly tarballs.
* v2.0.x and v2.1.x
   * Nothing much.  PRs keep trickling in.
* PR 3717 - declare it a bug.
* v3.0.0
   * Some outstanding PRs that are just waiting for Reviews.
   * 
* BLOCKER - Serious issue on v3.0.0 
   * Vader - https://github.com/open-mpi/ompi/issues/3821
   * RDMA interface in side of OB1 rget protocol.
      * vader, ugenie, openib all support rget.
   * The fix is to remove the fragmentation,  but this ruins the BTL pipelining.
   * It LOOKs like it's under the eager limit, but really, it was much bigger, but when you look it, the size is wrong.
* Schedule for v3.0.0 - Originally was scheduled for June.
   * Took a little longer on getting PMIx, and testing infrastructure.
   * Will talk later about testing tarballs for release, rather than git clone.
   * Howard will nping Vidia on testing.
   * v3.0.0 PMIx 2.0 is good.   Will merge last bugfix.
   * Outstanding Blockers
      * [[https://github.com/open-mpi/ompi/issues/3821]]
      * Brian will look at hargroves tonight, and come back with a list... most of these either blockers or documentation items.
   * Do another RC tomorrow and get feedback.

