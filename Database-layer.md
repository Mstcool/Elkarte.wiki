**Object oriented database layer**

ElkArte implements an object oriented database layer, supporting multiple database systems.

**Changes from SMF:**

Functions previously available in $smcFunc[] array have been redesigned as methods of the database classes, to make them easier to use, improve, reimplement for other database systems, and update.

Functions from _core database layer_ -> **Database** object, corresponding methods.
* example:  $smcFunc\['db_query'\]($params) -> $db->query($params)
* to retrieve a Database object, call database() function: $db = database();
* the object oriented version has the same list of parameters as the function had, in its $smcFunc version. Therefore it's a straightforward switch to it, for both core and addons/externals. Just replace the $smcFunc array itself with $db->function_name().
* under the hood, the Database object is created for your respective system.
* Database is an interface, which Database_MySQL (respectively Database_PostgreSQL, Database_SQLite) implement.

Functions from 'search' extension -> DBSearch object, corresponding methods.
* example: $smcFunc\['db_search_query'\]($params) -> $db_search->search_query($params)
* to retrieve a DbSearch object, call db_search() function: $db_search = db_search();
* you no longer need to call db_extend('search'), only directly db_search().
* $smcFunc\['support_ignore'\] has moved to Database object. So you'll find it as $db->support_ignore(), where $db is returned by database().
* the object oriented version has the same list of parameters and behavior.
* under the hood, the DbSearch object is created for your respective system.
* DbSearch is an interface, which DbSearch_MySQL (respectively DbSearch_PostgreSQL, DbSearch_SQLite) implement.

Functions from 'packages' extension -> DBTable object, corresponding methods.
* example: $smcFunc\['db_list_columns'\]($params) -> $db_table->db_list_columns($params)
* to retrieve a DbSearch object, call db_search() function: $db_search = db_search();
* you no longer need to call db_extend('search'), only directly db_search().
* $smcFunc\['support_ignore'\] has moved to Database object. So you'll find it as $db->support_ignore(), where $db is returned by database().
* the object oriented version has the same list of parameters and behavior.
* under the hood, the DbSearch object is created for your respective system.
* DbSearch is an interface, which DbSearch_MySQL (respectively DbSearch_PostgreSQL, DbSearch_SQLite) implement.