libsigscan was developed to provide a highly optimized way of scanning for binary signatures e.g. those used in the headers of file formats.

In libsigscan terminology:

* pattern; a binary string containing a "pattern" of bytes unique for the (file) format, e.g. "\x89PNG\x0d\x0a\x1a\x0a" for PNG.
* signature; a binary pattern, sometimes with a fixed location, that identifies a specific (file) format;
* bounded signature; a signature that has a fixed location either relative from the start or the end of (file) data;
* unbounded signature; a signature that has no fixed location and can appear anywhere in the (file) data.

Signature scanning approaches:

* brute-force signature scanning;
* bound signature scanning;
* unbound signature scanning.

# Brute-force signature scanning
The brute-force signature scanning approach consists of comparing every byte in the (file) data to see if it matches the signature.

# Bound signature scanning
The bound signature scanning is to only scan the parts of the (file) data where the signature is expected to be.

# Unbound signature scanning
