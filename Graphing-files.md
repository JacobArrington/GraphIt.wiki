## Converting Files to Chart Data

The conversion process is divided into two main steps: 

1. **Processing the uploaded data file.**
2. **Configuring the chart parameters based on the processed data.**

### Processing the Uploaded Data File

The following Python code maps the MIME types to file extensions and then uses the appropriate pandas function to read the file into a DataFrame. If the file type is not supported, it raises a ValueError.

```python
def convert_to_chart(file_name, file_type):
    # file Prep
    storage_client = Config.STORAGE_CLIENT
    bucket_name ='graphit_bucket'
    blob_name = file_name
    bucket = storage_client.get_bucket(bucket_name)
    blob = bucket.blob(blob_name)

    mime_to_extension = {
        'text/csv': 'csv',
        'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet': 'xlsx',
        'application/json': 'json'
    }

    file_extension = mime_to_extension.get(file_type)

    df = None
    if file_extension == 'csv':
        file_as_string = blob.download_as_text()
        df = pd.read_csv(io.StringIO(file_as_string))
   
    elif file_extension == 'json':
        file_as_string = blob.download_as_text()
        df = pd.DataFrame(json.loads(file_as_string))
    else:
        raise ValueError("Unsupported file type")

    if df is not None:
        print(df.head)

    chart_data = []
    for index, row in df.iterrows():
        row_dict = row.to_dict()
        chart_data.append(row_dict)

    print(chart_data[:5])
    return chart_data
```

After the file is successfully read into a DataFrame, each row is converted into a dictionary and appended to the `chart_data` list.

### Configuring the Chart Parameters

After obtaining the processed data, the chart parameters need to be set. In this application, a hook is used to set these parameters based on the type of the first data element in each column.

```javascript
useEffect(() => {
    if (selectedFileData && selectedFileData.length > 0) {
        const keys = Object.keys(selectedFileData[0]);
        keys.forEach((key) => {
            if (typeof selectedFileData[0][key] === "string") {
                setXAxisKey(key);
            }
            else if (typeof selectedFileData[0][key] === "number") {
                setBarDataKey(key);
            }
        });
    }
}, [selectedFileData]);
```
The useEffect hook goes through the keys of the first data row and checks the type of each value. If the value is a string, it sets the key as the xAxisKey. If it is a number, it sets the key as the barDataKey.

This approach allows the chart to dynamically adapt to the structure of the input data.
