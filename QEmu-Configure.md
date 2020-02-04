## Optional Features
* sparse - sparse checker
* * [Ref](https://lists.gnu.org/archive/html/qemu-devel/2008-10/msg00275.html) This adds support for running the sparse checker during the build
process.  Left it off by default for now, build becomes very noisy with
sparse checking turned on as it has to complain alot (partly even in the
system headers!).  The qemu code base needs quite some cleanups before
we should consider turning it on by default.
