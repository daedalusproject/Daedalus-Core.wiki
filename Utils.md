# Update model from database backend

`perl script/daedalus_core_create.pl model CoreRealms  DBIC::Schema Daedalus::Core::Schema::CoreRealms create=static components=TimeStamp overwrite_modifications=1 'dbi:mysql:database=daedalus_core_realms;host=localhost' YOUR_USER YOUR_PASSWORD`
