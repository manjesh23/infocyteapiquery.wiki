Export Pandas DataFrame to Excel File

    >>> with pd.ExcelWriter(cname + '.infocyte.xlsx') as writer:
    ...    icdata.to_excel(writer, sheet_name='Alerts')

Replace the file name with desired one and also the sheet name.

Syntax below.

    >>> with pd.ExcelWriter('<Excel_FileName>.xlsx') as writer:
        ...    icdata.to_excel(writer, sheet_name='<Excel_SheetName>')

#### Note:
`import pandas as pd`

or

use the `infocyteapiquery.pd`

---