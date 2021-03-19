Pandas DataFrame to JSON Format

    # Convert Pandas DataFrame into json object (Dict Object)
    >>> adjson = alertdetails.reset_index().to_json(orient='index')
    
    # Convert Pandas DataFrame into json object (List Object)
    >>> adjson = alertdetails.reset_index().to_json(orient='records')

    # Import JSON Module
    >>> import json
    
    # Load JSON Data and Store in variable
    >>> alertdetailsjson = json.loads(adjson)
    
    # JSON Dump and Print Data on screen
    >>> print(json.dumps(alertdetailsjson, indent = 3))