The `developer` module plugin, bundled with Pair_example, allows you to create a new module including an ActiveRecord class, the full set of MVC files with all HTML layouts for a complete [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) functionality starting from a database table.

## Create a new db table

The construction of a new module starts by creating a database table. Let’s create a sample table named `persons`. Look the following example:

Field | Type | Length | Unsigned | Nullable | Key | Default | Extra
----- | ---- | ------ | :------: | :------: | :---: | :-----: | :---:
id       | int      | 11              | √ |   | PRI |      | auto_increment
name     | varchar  | 100             |   |   |     |      |
birthday | datetime |                 |   |   |     |      |
sex      | enum     | 'Male','Female' |   | √ |     | NULL |
height   | decimal  | 5,2             |   | √ |     | NULL |
married  | tinyint  | 1               |   |   |     |      |

## Start the wizard

When done, press the Start button in the `Developer` module default view.

<img src="https://github.com/viames/Pair_example/wiki/files/developer-start.png" width="240">

This list shows all the tables not linked to any ActiveRecord class of your web project.

<img src="https://github.com/viames/Pair_example/wiki/files/tables-list.png" width="480">

Selecting the creation of only the Class or the whole module starts the wizard.

<img src="https://github.com/viames/Pair_example/wiki/files/developer-wizard.png" width="480">

This is an example of creating a module. On the page above you can choose the name of the module, the name of the single object, which will correspond to a row in the associated table, and two other options. 

## MySQL columns and PHP variables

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