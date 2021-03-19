Filter data using hostname in 'AlertDetails'

    >>> from infocyteapiquery import infocyteapiquery as ic
    >>>
    >>>
    >>> cname = "m...n"
    >>> apikey = "J...q"
    >>> apiquery = "AlertDetails"
    >>>
    >>> alertdetails = ic.query(cname, apikey, apiquery)
    Loading AlertDetails
    >>>

### List all hostnames:

    >>> alertdetails['hostname']
    0          moon.blrtaclab.local
    1                       manjesh
    2       jupiter.blrtaclab.local
    3                       manjesh
    ...
    ...
    180                     manjesh
    181    magnetar.blrtaclab.local
    182        moon.blrtaclab.local

### List all unique hostnames:

    >>> alertdetails.sort_values(by=['hostname']).drop_duplicates(subset='hostname', keep="last")['hostname']
    144    desktop-00nk4it.info.lab
    50      jupiter.blrtaclab.local
    181    magnetar.blrtaclab.local
    7                       manjesh
    105             manjesh-offline
    182        moon.blrtaclab.local
    Name: hostname, dtype: object

