# January 2017 Open MPI Developer's Meeting

# Logistics:
* Start: 9am, ...
* Finish: 1pm, ...
* Location: TBD, San Jose, CA, USA
* Attendance fee: ...

# Location:
...

# Attendees
Please both register (link to register: TBD) and add your name to the wiki list below if you are coming to the meeting:

1. 

# Topics Still To Discuss

* Should we allow variadiac macros?  They're part of C99.
  * E.g., OBJ_NEW to allow constructors with arguments.
* `btl`s are opened even if `pml` and `osc` components will not use them.
  * Can we devise a way to avoid loading the `btl`s if they are not going to be used in a run?
  * This is a bit of a chicken-and-egg problem due to component selection...
