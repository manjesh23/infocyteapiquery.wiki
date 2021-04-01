Export Pandas DataFrame to SQLite File (.db)

    from sqlalchemy import create_engine
    alerttab = "Alerts"
    engine = create_engine('sqlite:///'+cname+'.infocyte.db', echo=False)
    sqlite_connection = engine.connect()
    icdata.to_sql(alerttab, sqlite_connection, if_exists='fail')
    sqlite_connection.close()


Replace the file name with desired one and also the table name.

Syntax below.

    alerttab = "<TableName>"
    engine = create_engine('sqlite:///'<File_Name>.db', echo=False)
    icdata.to_sql(alerttab, sqlite_connection, if_exists='fail')
    
    if_exists{‘fail’, ‘replace’, ‘append’}, default ‘fail’
        How to behave if the table already exists.
        fail: Raise a ValueError.
        replace: Drop the table before inserting new values.
        append: Insert new values to the existing table.