Welcome to the scrapbook wiki!

Text here...

In the last few months of the mono MD repo, there were changes introduced to fix some random crashes due to concurrent access to libgit2 being problematic.  It is possible that these concurrency aspects might still not be right, although it looks as if the LibGit2Sharp calls use a dedicated ("Libgit2") thread, which suggests otherwise.  

Up until MD7.2, cloning was done in a single ``LibGit2Sharp.Repository.Clone`` operation, with ``CloneOptions.RecurseSubmodules = true`` (equivalent to ``git clone <repo> --recurse-submodules`` but at MD7.8 (ish) the initial clone was done with ``RecurseSubmodules = false``, followed by a call to a new routine (RecursivelyCloneSubmodules) which does the equivalent of ``git submodules update --init``.  This may have been just to give more granularity to the cloning operation, or perhaps because the submodule operations were somewhat problematic.  

Whatever the reason, it is the call into LibGit2Sharp, to ``repo.Submodules.Update (sm.Name, updateOptions)`` which fails for the "git://" protocol.  At this call, the only difference between the initial conditions (ie CloneOptions, UpdateOptions, etc) seems to be in the url (``git://path/to/repo`` or ``http://path/to/repo``  which suggests that the problem may lie in LibGit2Sharp rather than in dotdevelop.  However, I've not yet had time to set up a simple test program to verify this.

Up until MD7.8.4, ``GitRepository.OnCheckout`` did not use asynchronous tasks (this seems to have come in about MD8.4, in Sept 2019), so the code may not have had very long to stabilise before MD was abandoned.  The code is rather difficult to follow and hard to manage, so some refactoring for further debugging might be useful.