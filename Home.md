Welcome to the scrapbook wiki!

I've had the following (different) results with recent versions of ``dotdevelop`` 

In all cases the repository used is https://github.com/dotdevelop/xwt     

``dotdevelop_oe_8.4.3.12``  Fails to check out github repo, with error ``invalid Version 0 on git_proxy_options``  

``dotdevelop_oe_8.6``  Checks out github repo successfully with all of the available protocols.  

This then Loads and all packages are restored OK, but crashes with a ``SIGSEGV`` when the Solution pad is opened.

However, ``dotdevelop_oe_8.4.3.12`` can open this repo/solution without crashing, and go on to build and run it OK.

``dotdevelop main``  ``commit ecbe8d3cc1a`` (latest).  Checks out repo OK using ``git://`` protocol, but fails with error `there is no TLS stream available` using `http://` or `https://` protocols.  Like ``dotdevelop_oe_8.6``, crashes with ``SIGSEGV`` if Solution pad is clicked.  

I've no facilities for debugging any of these versions (dotdevelop won't yet build itself!) but perhaps the differences between these versions might suggest something.
