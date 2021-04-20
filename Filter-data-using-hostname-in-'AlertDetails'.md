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

#### 'alertdetails' is a variable containing all the alert details.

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

### Search for sepcific hostname:
##### (Using `<manjesh>` as search string)

    >>> alertdetails.loc[alertdetails['hostname'] == 'manjesh']['hostname']
    1      manjesh
    3      manjesh
    4      manjesh
    ...
    ...
    168    manjesh
    173    manjesh
    180    manjesh
    Name: hostname, dtype: object

### OR

    >>> alertdetails[alertdetails.hostname.str.contains('manjesh',regex=True)]['hostname']
    1               manjesh
    3               manjesh
    4               manjesh
    ...
    ...
    105    manjesh-offline
    ...
    ...
    173             manjesh
    180             manjesh
    Name: hostname, dtype: object

### OR

    >>> alertdetails[alertdetails.hostname.str.fullmatch('manjesh', case=False)]['hostname'] # Strict String Match 
    1      manjesh
    3      manjesh
    4      manjesh
    ...
    ...
    173    manjesh
    180    manjesh
    Name: hostname, dtype: object

### Search for specific hostname and get corresponding filename:

    >>> alertdetails.loc[alertdetails['hostname'] == 'manjesh'][['hostname','name']]
        hostname                               name
    1    manjesh                     calculator.exe
    3    manjesh                           calc.exe
    4    manjesh                     calculator.exe
    5    manjesh             tftpd64-4.64-setup.exe

### Search for specific hostname and get corresponding fileRepId:

    >>> alertdetails.loc[alertdetails['hostname'] == 'manjesh'][['hostname','fileRepId']]
        hostname                                 fileRepId
    1    manjesh  74fe96a814c4a2c30643f453ec9b791f8c772452
    3    manjesh  ed13af4a0a754b8daee4929134d2ff15ebe053cd
    4    manjesh  74fe96a814c4a2c30643f453ec9b791f8c772452
    5    manjesh  e53df45b9994f7d02b48b0e002d5e06f00535bc6

### Search if an Alert exist using a hash and get the corresponding filename
    >>> (alertdetails[alertdetails['sha256'] == "bff0846b3797a38d44b0ffafdbfc4f822d56e519a0da0090c443587f0fff1971"])['name']
    1    winhttp.dll
    Name: name, dtype: object

    >>> icans[icans['sha256'] == "bff0846b3797a38d44b0ffafdbfc4f822d56e519a0da0090c443587f0fff1971"][['name','path']]
          name                             path
    1  winhttp.dll  c:\windows\system32\winhttp.dll