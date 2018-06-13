The `developer` module plugin, bundled with Pair_example, allows you to create a new module including an ActiveRecord class, the full set of MVC files with all HTML layouts for a complete [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) functionality starting from a database table.

This list shows how the columns of the table are interpreted by Pair when a new module is created thru the wizard:

MySQL column type 		| Pair default cast | PHP type
-----------------		| ----------------- | --------
bool<br>boolean<br>tinyint(1)<br>smallint(1)<br>mediumint(1)<br>int(1) | bool | bool
tinyint(>1)<br>smallint(>1)<br>mediumint(>1)<br>int(>1)<br>year | int | int
dec<br>decimal<br>double<br>double precision<br>fixed<br>float<br>numeric<br>real | float | float
date              		| date | DateTime
datetime<br>timestamp	| datetime | DateTime
char<br>varchar<br>text<br>enum<br>json<br>bigint<br>time | string | string
set							| csv | array:string