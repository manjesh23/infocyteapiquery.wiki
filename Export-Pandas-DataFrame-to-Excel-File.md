Export Pandas DataFrame to Excel File

    >>> with pd.ExcelWriter(cname + '.infocyte.xlsx') as writer:
    ...    icdata.to_excel(writer, sheet_name='Alerts')

