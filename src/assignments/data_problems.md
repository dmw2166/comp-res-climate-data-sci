# Assignment: Data Formats and Access

In lecture we saw that climate data come in a handful of structures (tabular, array, vector, unstructured), that they are stored either as text or as binary files, and that a reproducible workflow fetches its data with code instead of with clicks.

In this assignment you will track down five real datasets, look inside each one, and document what you find.
You will use only tools you already know: the Unix shell, JupyterLab, Markdown, and Git.
**No Python is required.**

| Part | Dataset | Provider | What it teaches |
|:----:|---------|----------|-----------------|
| 1 | Monthly CO₂ at Mauna Loa | NOAA Global Monitoring Laboratory | A text table that carries its metadata in a header |
| 2 | Water level at The Battery during Hurricane Sandy | NOAA Tides and Currents | A web API, and one dataset in three formats |
| 3 | Sea surface temperature, July 2023 (ERSSTv5) | NOAA NCEI | A binary array file (NetCDF) |
| 4 | Country boundaries | Natural Earth | Vector data (a shapefile) |
| 5 | Global precipitation (GPCP) | NOAA Physical Sciences Laboratory | Reading metadata without downloading the data |

## What to hand in

Create a folder called `data_formats` in your assignments repository. When you are done it should contain two files:

- `data_report.md`: your answers. For every question that you answered with a command, include the command and the answer.
- `get_data.sh`: a shell script that downloads every data file you used.

Commit those two files and push them to GitHub. **Do not commit the data files themselves.**

## Commands you will need

Most of these appeared in the Unix lecture and assignment. The ones marked *new* are explained here.

| Command | What it does |
|---------|--------------|
| `head`, `tail`, `less`, `cat` | Look at the beginning, the end, or all of a text file |
| `wc -l` | Count lines |
| `grep` | Find lines that match a pattern. `grep -c` counts them and `grep -v` keeps the lines that do *not* match |
| `sort` | Sort lines. `sort -t, -k2 -n` sorts numerically on the second comma-separated column |
| `ls -l` | List files with their sizes in bytes |
| `unzip` | Unpack a zip archive. `unzip file.zip -d folder` unpacks it into `folder` |
| `curl` (*new*) | Download from a URL. `curl -O URL` saves the file under its own name, and `curl -o name "URL"` saves it under a name you choose |
| `file` (*new*) | Guess what kind of file something is by looking at its contents |
| `ncdump -h` (*new*) | Print the header (the metadata) of a NetCDF file |

Put quotes around any URL that contains `?` or `&`. Otherwise the shell will try to interpret those characters.

## Part 1. A text table with a header: CO₂ at Mauna Loa

The Mauna Loa record is the longest continuous measurement of atmospheric CO₂. NOAA publishes the monthly means as a plain text file:

    https://gml.noaa.gov/webdata/ccgg/trends/co2/co2_mm_mlo.csv

Download it with `curl -O` and look at the top of it with `head -50`.

1. How many lines of the file are comments (lines that start with `#`)? How many lines are left once you remove them?
2. Which line holds the column names, and what are the columns?
3. What are the first and the most recent months in the record, and what was the monthly average CO₂ in each?
4. In the earliest rows, the last three columns contain `-1`, `-9.99` and `-0.99`. What do those values mean? Quote the sentence in the header that tells you.
5. Suppose you computed the average of the `sdev` column without reading the header. What would go wrong?
6. According to the header, who should you contact about these data?

## Part 2. One dataset, three formats: Hurricane Sandy at The Battery

NOAA runs a tide gauge at The Battery, at the southern tip of Manhattan. Its data are served by an *API*: instead of a fixed file, you build a URL that describes what you want, and the server writes the file for you.

    https://api.tidesandcurrents.noaa.gov/api/prod/datagetter?product=water_level&station=8518750&begin_date=20121028&end_date=20121031&datum=MLLW&units=metric&time_zone=gmt&format=json

Everything after the `?` is a list of `name=value` settings joined by `&`. The documentation for the settings is at <https://api.tidesandcurrents.noaa.gov/api/prod/>.

1. Download the data as JSON, and save it as `battery_sandy.json`. Remember the quotes around the URL.
2. Look at the file with `head -c 500 battery_sandy.json`, then open it from the JupyterLab file browser, which shows JSON as a tree you can expand. What are the two top-level keys, and what does each one hold?
3. Use the API documentation to find out what `t` and `v` are. What are the units of `v`, and what is it measured relative to? Which settings in the URL decided that?
4. Change **one** setting in the URL to get the same data as CSV, and then as XML. Save them as `battery_sandy.csv` and `battery_sandy.xml`.
5. Compare the sizes of the three files with `ls -l`. They contain the same numbers. Why is the JSON file about twice the size of the CSV file?
6. How many observations are there, and how many minutes apart are they?
7. With a single line of shell commands on the CSV file, find the highest water level and the time it occurred. What was that in New York local time? (New York was 4 hours behind GMT on that date.)
8. Which of the data structures from lecture best describes the JSON file? Which best describes the CSV file?

## Part 3. A binary array file: sea surface temperature

NOAA's Extended Reconstructed Sea Surface Temperature (ERSSTv5) is a global gridded dataset. Each month is published as one NetCDF file. This is July 2023:

    https://www.ncei.noaa.gov/pub/data/cmb/ersst/v5/netcdf/ersst.v5.202307.nc

1. Download the file, then look at it with `head -c 300`. What do you see, and why?
2. Run `file` on it. What format does `file` report? (Current NetCDF files are written inside an HDF5 container, which is why the answer is not simply "NetCDF". Both formats are in the *Array Data* section of the lecture.)
3. Run `ncdump -h` on it to print the header, and answer from the header:
    1. What are the dimensions, and how long is each one?
    2. What are the two data variables, what are their units, and what type of number is each stored as?
    3. What value marks a missing value (look for `_FillValue`)? Why would a sea surface temperature dataset have missing values at all?
    4. Which metadata conventions does the file follow?
    5. What is the license?
    6. What is the DOI of the dataset? You will need it in Part 6.
4. A `float` takes 4 bytes. Work out how many bytes the two data variables should take together, and compare your number with the size of the file from `ls -l`. What accounts for the difference?

If `ncdump` is not installed, open a new notebook and run this cell instead. It prints the same information:

```python
import xarray as xr
xr.open_dataset('ersst.v5.202307.nc').info()
```

## Part 4. Vector data: country boundaries

Natural Earth publishes free map data. Download the country boundaries:

    https://naturalearth.s3.amazonaws.com/110m_cultural/ne_110m_admin_0_countries.zip

1. Unzip it into a folder called `countries` and list what is inside, with sizes.
2. A "shapefile" is really several files that travel together. Run `file` on all of them. Which are text and which are binary?
3. Print the `.prj` file with `cat`. What coordinate system are the boundaries stored in?
4. Print the `.cpg` file. What does it tell you? (See the *Text Data* section of the lecture.)
5. Which file is the largest? One of the files holds the shapes of the countries and another holds a table of information about each country, such as its name and population. Make a guess about which is which, and say what you based it on.

## Part 5. Looking before you download: remote metadata

Some servers let a program read part of a dataset without downloading the whole file. The protocol is called OPeNDAP, and it starts with metadata. This is the monthly precipitation analysis from the Global Precipitation Climatology Project (GPCP):

    https://psl.noaa.gov/thredds/dodsC/Datasets/gpcp/precip.mon.mean.nc

Do not download this file. Add `.dds` to the end of the URL and fetch that with `curl` (no `-O`, so that it prints to the screen).

1. What is the main variable, and what are its dimensions and their lengths?
2. `Float32` means 4 bytes per value. How many megabytes would the main variable take if you downloaded all of it? How many bytes did you download to find that out? (Pipe the output of `curl -s` into `wc -c`.)
3. Now add `.das` instead of `.dds` and read the result with `less`. What are the units of the main variable, what is the title of the dataset, and what value marks missing data?
4. Time is stored as a plain number. What are its units?
5. In one sentence: why is it useful to be able to read the metadata before deciding whether to download a dataset?

## Part 6. Citing data: persistent identifiers

A DOI is a permanent identifier for a dataset or a paper. Use the DOI you found in Part 3.

1. A DOI can hand you a formatted citation. Run this command, with the DOI in place of the dots, and paste the result into your report:

        curl -LH "Accept: text/x-bibliography; style=apa" https://doi.org/...

2. Run `curl -sI https://doi.org/...` and find the line that starts with `location`. Where does the DOI point today?
3. In one sentence: why should a paper cite the DOI and not the web address you found in question 2?
4. Of the five datasets in this assignment, which was the hardest to find a citation or a license for? Which FAIR principle from lecture does that fall short of?

## Part 7. Your data inventory

In `data_report.md`, make a Markdown table with one row for each of the five datasets and these columns:

| Dataset | Provider | Format | Text or binary | Structure | Size | Where the metadata live |
|---------|----------|--------|----------------|-----------|------|-------------------------|

*Structure* is one of the types from lecture: tabular, array, vector, or unstructured. For Part 5, give the size you calculated.

Then add a sixth row for a dataset that **you** find. Choose something you might want to use in your final project. The {doc}`Final Projects <../projects>` page lists places to look. Give its URL in your report. If the file is smaller than 50 MB, download it and inspect it with the tools from this assignment. If it is larger, fill in the row from its documentation.

## Part 8. Make it reproducible, and hand it in

1. Put every download command you used into `get_data.sh`, in order, including the `unzip`. Use `#` comments to say which part each command belongs to.
2. Test it. Make a new empty folder, copy only `get_data.sh` into it, run `bash get_data.sh`, and check that all the files arrive.
3. Commit `data_report.md` and `get_data.sh` to your assignments repository and push. Run `git status` first to make sure that you are not adding any data files.
