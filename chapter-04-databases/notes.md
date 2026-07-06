# Relational Databases

A relational database stores data in tables. Each table holds rows of a single kind
of thing, such as users or orders, and each column holds one field of that thing. A
primary key is a column whose value uniquely identifies a row, and a foreign key is a
column that points to the primary key of another table, which is how tables relate.

Designing a schema means deciding which tables exist, what columns they hold, and how
they connect. Normalisation is the practice of splitting data so that each fact is
stored once, which avoids the errors that come from keeping the same value in several
places.

Queries read and change the data. A select statement reads rows, often filtered by a
condition and joined across related tables. Insert, update, and delete statements add,
change, and remove rows. As a schema changes over time, migrations record those
changes so the database can be rebuilt or updated in a controlled way.
