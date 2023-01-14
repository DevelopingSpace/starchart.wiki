## What Is MySQL?

MySQL is an open source relational database management system (RDBMS), using [GPL (GNU General Public License)](https://www.gnu.org/licenses/license-list.html). “**SQL**” means [Structured Query Language](https://www.w3schools.com/sql/sql_intro.asp), which is used to access and interact with databases. “My” comes from the co-founder Monty Widenius's daughter, My.
**[Relational databases](https://aloa.co/blog/relational-vs-non-relational-database-pros-cons#:~:text=So%2C%20what%27s%20the%20difference%3F,of%20a%20laundry%20list%20order.)** store data in tables with rows and columns, and two tables might have relationships between them.

It is client/server based with multithreaded SQL server(s) to support different programs, libraries, tools, APIs, and back ends.
For a MySQL server dedicated machine, you can adjust settings to utilize all of the CPU, memory, and I/O capacity.
It requires little or no attention, and can scale up to clusters of machines connected in a network.
MySQL servers are originally developed to handle large databases, with focus on speed, security, and connectivity.

For more information on MySQL, please see the [official documentation](https://dev.mysql.com/doc/refman/5.7/en/what-is-mysql.html).

## Technical Overview

**Language:** 
MySQL is written in C/C++. 

As the name suggests, it uses SQL. Here is [a list of SQL keyword](https://dev.mysql.com/doc/refman/5.7/en/keywords.html) and [statements](https://dev.mysql.com/doc/refman/5.7/en/sql-statements.html) for MySQL.

MySQL API can work with C, C++, Eiffel, Java, Perl, PHP, Python, Ruby, and Tcl. It also has connector programs for .NET, C++, and so on. See [here](https://dev.mysql.com/doc/refman/5.7/en/connectors-apis.html) for details.

**List of data types:** signed/unsigned integers 1, 2, 3, 4, and 8 bytes long, FLOAT, DOUBLE, CHAR, VARCHAR, BINARY, VARBINARY, TEXT, BLOB, DATE, TIME, DATETIME, TIMESTAMP, YEAR, SET, ENUM, and OpenGIS spatial types (geospatial data).

**Connectivity:** Clients connect via TCP/IP sockets (Any platform), [named pipes](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipes) (Windows), or [Unix domain socket files](https://serverfault.com/questions/124517/what-is-the-difference-between-unix-sockets-and-tcp-ip-sockets) (Unix). 

**Security:** Host-based verification and encryption of password (SHA-256 hashing)

It support different time zones and localization.

The [official site](https://dev.mysql.com/doc/refman/5.7/en/features.html) has more details on the features.

## Installation And Upgrade
The official sites has a list of [MySQL community downloads](https://dev.mysql.com/downloads/), such as [free community server](https://dev.mysql.com/downloads/mysql/). Each has a brief description, installation instruction, and documentation.

There are also [installation and upgrade guides](https://dev.mysql.com/doc/refman/5.7/en/installing.html) for different platforms, such as Windows and Linux.

## Interacting With MySQL Server

As mentioned in [technical overview](https://github.com/Seneca-CDOT/starchart/wiki/MySQL#technical-overview) section, you can use APIs and connectors to work with MySQL in different languages.

MySQL also has different [client programs](https://dev.mysql.com/doc/refman/8.0/en/programs-client.html) for interacting with MySQL server.
An example is [mysql](https://dev.mysql.com/doc/refman/5.7/en/mysql.html), a command-line client that can be used to interact with a MySQL server using commands and SQL statements (See [tutorial](https://dev.mysql.com/doc/refman/5.7/en/tutorial.html)).

Alternatively, [Prisma](https://www.prisma.io/docs/concepts/database-connectors/mysql) also supports connection to MySQL databases.