This documentation details the syntax and options available for querying the VoteView database either from the `R` package `Rvoteview` or from the [VoteView website](http://voteview.polisci.ucla.edu).

General Syntax
==============

Queries generally take the following form:

`fieldname:fieldquery`

For example, if we wanted to search an index of all of the text fields, we could use:

`alltext:iraq war`

Everything following a field name and a colon will be passed as an argument for that field until a new field name (defined as text followed by a colon) is found). For example,

`alltext:iraq war congress:110`

will search for all bills that have a high score for "iraq" and "war" in the full text index and are in the 110th session of Congress. It is also possible to just put text at the beginning of a query. Any word that precedes the first field name will be passed to the full text index. Therefore the above example is identical to:

`iraq war congress:110`

Note, you cannot place alltext queries without the `alltext` field name unless the are the first words in the query. Therefore

`congress:110 iraq war`

would NOT work as the query parser would try to search for the "iraq war" congress, which makes no sense. Of course,

`congress:110 alltext:iraq war`

will work just fine.

Furthermore, fields are implicitly joined by AND statements. We can explicitly join fields by AND and OR statements. For example, if we wanted bills on Iraq in the 110th Congress or the 111th session of the House, we could use the following:

`alltext:iraq (congress:110 OR (congress:111 AND chamber:House))`

There are several different fields one can query. Each field has a type, and each type accepts a certaint kind of input. We document these in turn below.

Field Types
===========

Field Names
===========

Queries by Type
===============

Examples
========
