# Building and using the 1.0 nanocube and API

## Prerequisites

You'll need gcc 4.7 or later, LLVM 3.2's clang or later, or some other compiler with good support for the C++-11 standard. We routinely build and use nanocubes on modern Linuxes (say, Ubuntu 12.04) and OS X 10.8.

You'll need a recent version of boost as well (we run 1.54).

On OS X:

    $ git clone https://github.com/laurolins/nanocube.git
    $ git checkout 1.0
    $ ./bootstrap
    $ CC=clang CXX=clang++ CXXFLAGS="-std=c++11 -stdlib=libc++" ./configure
    $ make

On Linux:

    $ git clone https://github.com/laurolins/nanocube.git
    $ git checkout 1.0
    $ ./bootstrap
    $ ./configure
    $ make

Then, get some example data:

    $ wget http://cscheid.net/static/brightkite.dmp.gz

Then, to run the server:

    $ gunzip -c brightkite.dmp.gz | src/stree_serve --tbin=2008_1h --levels=25 --rf=100000

When this is done, an HTTP server on port 29512 will open. In a different shell, then, type the following:

    $ cd nanocube/api/js
    $ python -m SimpleHTTPServer

This should open an HTTP server on port 8000. Then, fire up Chrome, and visit [http://127.0.0.1:8000/examples/brightkite.html](http://127.0.0.1:8000/examples/brightkite.html).

Other examples from the examples directory will also work, but notice that they will be querying data from nanocubes.net instead of your local machine.