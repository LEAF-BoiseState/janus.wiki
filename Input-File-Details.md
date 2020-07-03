* counties_shp.shp: Shapefile of counties within the area of interest. This should have county names and a single identifier for each polygon.

* cdl.txt: cropland data layer raster. If another landcover data set is being used this is not needed. 

### key_file.csv
This file must have the following column titles 'CDL_id', 'CDL_name', 'GCAM_id', 'local_GCAM_id', 'GCAM_id_list', 'GCAM_name', 'GCAM_cat', 'local_GCAM_id_list', 'local_GCAM_name', 'local_cat'.

Columns that start with 'local' are where the file can be modified to create location specific land cover categories.

'GCAM_id' and 'local_GCAM_id' are the conversion columns where the destination id (either GCAM or local categories) is matched with each original CDL id.

'CDL_id', 'CDL_name', 'GCAM_id' and 'GCAM_name' are set based on the original CDL data and GCAM categorization.

'id_list' are numeric identifiers for each category associated with crop names of output categorization ('GCAM_name', 'local_GCAM_name'). If these change, update `dist2city` function with the correct urban numeric identifiers

'cat' is the generic category for assigning agents:'ag' for agricultural, 'nat' for natural (e.g. water, wetland), or 'urb' for urban land covers.

## Profits
Profits may be either synthetic profits, from GCAM-USA or from an existing data source.

### Generate synthetic profit signals 
```python
generate_synthetic_prices <nc> <nt> <full_path/profits_file.csv> <path/profits_out.csv> 
```

`profits_file.csv`: csv with the number of rows equal to number of crops. Columns should be: crop name, crop ID, price function of choice, and 3 columns that contain parameters for the associated price function.

### GCAM - USA

```python
from janus import gcam_usa_price_converter
convert_gcam_usa_prices('<full_path/gcam_profits.csv', '<full_path/profits_out.csv>', '<full_path/key_file,csv>', <nc>, <nt>, <year>)
```
`gcam_profits.csv`: Full profit output from GCAM-USA; columns should be 'scenario', 'region', 'sector', followed by n columns of price in each modeled year with the model year as the column name.

`profits_out.csv`: first row is the crop ID, with the number of columns equal to the number of crops. The number of rows is equal to the number of model years + 1

### Other Profits data

If using other profits data, format the same as `profits_out.csv` and use `gcam` flag.
