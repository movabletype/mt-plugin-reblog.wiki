Reblog Version 2.3 supports the following versions of Movable Type:

* Movable Type 4.25 or later
* Movable Type 5.0x
* Movable Type 5.1x

## Additional Required Perl Modules

Beyond the CPAN modules included in MT's extlib directory, the following modules are required:

* [DateTime](http://search.cpan.org/~drolsky/DateTime-0.70/lib/DateTime.pm)
* [Date::Parse](http://search.cpan.org/~gbarr/TimeDate-1.20/lib/Date/Parse.pm)
* [Switch](http://search.cpan.org/~rgarcia/Switch-2.16/Switch.pm)

## Optional Perl Modules

To improve the performance of reblog, the following modules may also be installed.

* [XML::Liberal](http://search.cpan.org/~miyagawa/XML-Liberal-0.22/lib/XML/Liberal.pm)
* [XML::LibXML](http://search.cpan.org/~shlomif/XML-LibXML-1.88/LibXML.pod)

Movable Type developers may also wish to install:

* Six Apart's [MT::Test](https://github.com/movabletype/movable-type-test) for running unit tests.
