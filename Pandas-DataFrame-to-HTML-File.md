Pandas DataFrame to HTML File

        with open('Infocyte-Data.html', 'w') as html_file:
            html_file.write(icdata.to_html())

Replace the file name with desired one and also the table name.

Syntax below.

        with open('<html_file_name>.html', 'w') as html_file:
            html_file.write(icdata.to_html())
