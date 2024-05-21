# Model
[link]() to `Github` `User` model package

A few comments about the `User` type:
* CreatedAt - The RDMS adds it when it inserts the record;
* UpdatedAt - The RDMS adds it when it inserts the record, and updates when it updates any of the record's columns; 
* DeletedAt - The RDMS adds it when it deletes the record; used by filters selecting only active record(s);