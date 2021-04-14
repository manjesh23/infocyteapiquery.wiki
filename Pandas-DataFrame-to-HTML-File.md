Pandas DataFrame to HTML File

#### 1st method

    with open('Infocyte-Data.html', 'w') as html_file: # Replace the file name with desired one.
        html_file.write(icdata.to_html())

Syntax below.

    with open('<html_file_name>.html', 'w') as html_file:
        html_file.write(icdata.to_html())


#### 2nd method:


    html = icdata.to_html() # Replace "icdata" with pandas dataframe variable name.
    html_file = open("Infocyte-Data.html", "w") # Replace "Infocyte-Data" to desired filename.
    html_file.write(html)
    html_file.close()