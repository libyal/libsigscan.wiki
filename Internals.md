libsigscan was developed to provide a highly optimized way of scanning for binary signatures e.g. those used in the headers of file formats. Initially the ideas behind libsigscan were implemented in Python and were used in the [dfVFS](https://github.com/log2timeline/dfvfs) and [Plaso](https://github.com/log2timeline/plaso) project. Since Python was not the most optimal language for this purpose it was rewritten as a C library with Python bindings.

In libsigscan terminology:

* pattern; is a binary string containing a "pattern" of bytes unique for the (file) format, e.g. "\x89PNG\x0d\x0a\x1a\x0a" for PNG.
* signature; is a binary pattern, sometimes with a fixed location, that identifies a specific (file) format;
* bounded signature; is a signature that has a fixed location either relative from the start or the end of (file) data;
* unbounded signature; is a signature that has no fixed location and can appear anywhere in the (file) data.

# Signature scanning
In the design of libsigscan the following signature scanning approaches were defined:

* brute-force signature scanning;
* bound scanning tree-based signature scanning;
* unbound scanning tree-based signature scanning.

## Brute-force signature scanning
The brute-force signature scanning approach consists of comparing every byte in the (file) data to see if it matches the signature.

## Bound scanning tree-based signature scanning
In bound signature scanning only the parts of the (file) data where the signatures are expected to be are scanned.



## Unbound scanning tree-based signature scanning
