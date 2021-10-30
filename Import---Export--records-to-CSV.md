# Import CSV file

To import CSV file to any table add "{add:,importcsv}" tag to Catalog Layout. It will render an Upload button to import CSV files.

CSV File header will be compared to table field names to import the data to correct fields.

If no match found or the first line of the CSV file is not a header with field names then the field order will be used.

After the data import complete the web page will be reloaded automatically.

# Export records to CSV, JSON and XML

To export table to CSV add "{format:csv}" tag. It will render a CSV icon (button) with the link to download CSV file that contains same table and same fields as the page you have CSV icon on.

Another option is to create a separate layout to import the data to CSV, to render the page content as CSV.

Also adding &frmt=csv to the page url will force Custom Tables to convert the output to CSV

Formats available: csv, json, xml

