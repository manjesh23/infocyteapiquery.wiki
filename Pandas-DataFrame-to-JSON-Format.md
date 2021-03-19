Pandas DataFrame to JSON Format

    >>> adjson = alertdetails.reset_index().to_json(orient='records') # Convert Pandas DataFrame into json object
    >>> import json # Import JSON Module
    >>> alertdetailsjson = json.loads(adjson) # Load JSON Data and Store in variable
    >>> print(json.dumps(alertdetailsjson, indent = 3)) # JSON Dump and Print Data on screen
