# S-Parameters for Signal Integrity

My book, entitled ["S-parameters for Signal Integrity"](https://www.cambridge.org/core/books/sparameters-for-signal-integrity/2FD44B994CD054E4B844B358E8903A09) has finally been published by Cambridge University Press (February 2020).

The book is 700 pages and with anything that large, it is bound to have mistakes.  I'm reserving this page for news about the book and to maintain errata.

# Errata
****************
### page 15 -- top of page.
The current vector should be on the left and the voltage vector should be on the right.  i.e. i=Yv.

### page 43 -- middle of the page.
The equation for VS as a function of vp and ip has the incorrect sign.  The minus sign should be a plus sign.

### page 80 -- Line 31 of the listing.

The Touchstone 1.1 standard states that the option line is printed in the following order:

    # <frequency unit> <parameter> <format> R <Z0>

but this code is transposing the order of the parameter token and the format token.  This generally does not cause a problem, but has been fixed in later software releases.

On a similar note, the specification says that no more than four pairs of numbers should be written on a line.  This software always writes the numbers for a single frequency on an entire line.  This violates the specification for devices with more than two ports, but also doesn't generally cause a problem.  This has also been fixed in later software releases.

### page 359 -- just above equation (12.2)
I misspelled _following_.  I left out an _o_ and spelled it _follwing_.

### page 497 -- the large equation at the bottom of the page
the first _log_ should not be italic.  It should be upright roman.