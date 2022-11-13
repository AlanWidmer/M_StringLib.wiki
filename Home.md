Welcome to the M\_StringLib wiki!
=================================

Rules of MISRA
--------------

IEC 60601 does not specify any rules but does require that you have a coding standard and the coding standard could be audited as part of the product audit. Many projects choose MISRA as their coding standard because it is well established and generally accepted by auditors.
This library attempts to comply with the MISRA:1998 rules. The important rules for this string library are:

1.  No dynamic memory allocation (no MALLOC, no FREE)
2.  All switch statements must have a default case
3.  All nested if conditions must have a final else
4.  Single return point for every function
5.  All parameters are range checked

Doxygen documentation
---------------------

The functions in the library all contain comments formatted for Doxygen parsing. This allows a browsable set of documents to be created using the doxygen tool. See <http://www.doxygen.org> for details if you are not familiar with Doxygen use.
