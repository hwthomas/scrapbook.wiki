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
the #ifdefs check compile-time constants `GIT_SECURE_TRANSPORT` and `GIT_OPENSSL` which are set by the first pass of `cmake ..` as it tests the build environment, so an error is set only if these constants are *not* defined.  
A dis-assembly of 