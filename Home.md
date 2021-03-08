Welcome to the scrapbook wiki!

The error text "there is no TLS stream available" occurs *only* in libgit2/src/tls_stream.c -   

    int git_tls_stream_new(git_stream **out, const char *host, const char *port)
    {
        if (tls_ctor)
            return tls_ctor(out, host, port);

        #ifdef GIT_SECURE_TRANSPORT
            return git_stransport_stream_new(out, host, port);
        #elif defined(GIT_OPENSSL)
            return git_openssl_stream_new(out, host, port);
       #else
            GIT_UNUSED(out);
            GIT_UNUSED(host);
            GIT_UNUSED(port);  
  
            giterr_set(GITERR_SSL, "there is no TLS stream available");
            return -1;
        #endif
    }
the `#ifdefs` check compile-time constants `GIT_SECURE_TRANSPORT` and `GIT_OPENSSL` which are set by the first pass of `cmake ..` as it tests the build environment, so an error is set only if these constants are *not* defined. This suggests that the VersionControl addin is displaying the error message on Checkout with `http` or `https` protocols *not* because of a bug but because libgit2sharp.nativebinaries are being built without them.  

A dis-assembly of `libgit2-6777db8.so` confirms that there is no call to `git_stransport_stream_new` or `git_open_ssl_stream_new`  
I've not yet looked in detail into building the nuget package for LibGit2Sharp.Nativebinaries, and why (eg) `GIT_OPENSSL` is not being set.  
The `openssl 1.1.1j-1` package is definitely on my machine.  

@lytico - any suggestions?