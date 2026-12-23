# Assignment: Data Formats and Access

On June 7, 2023, smoke from wildfires in Quebec drifted south over the northeastern United States.
The sky over New York City turned orange, and for a few hours the city had the worst air quality of any major city in the world.

In the {doc}`lecture <../lectures/data>` we followed Hurricane Sandy through five datasets, each a different kind of data.
In this assignment you fetch five real datasets about the smoke and look inside each one.

| Part | What it shows | Kind of data | Format | Provider |
|:--:|--|--|--|--|
| 1 | Air pollution measured on the ground, hour by hour | Table | Delimited text | EPA AirNow |
| 2 | Where analysts saw smoke | Shapes (vector) | Shapefile | NOAA Hazard Mapping System |
| 3 | The smoke seen from space | Image (raster) | JPEG and PNG | NASA |
| 4 | Which satellite data files cover New York that day | Nested records | JSON | NASA |
| 5 | The weather pattern that steered the smoke | Grid (array) | NetCDF | NOAA Physical Sciences Laboratory |

**No Python is needed.** Everything is done in a terminal on the course JupyterHub with commands from the Unix lecture and the data lecture.

## What to hand in

Make a folder called `data_formats` in your assignments repository and work in it.

Write your answers in a Markdown file called `data_report.md`, with a heading for each part. Every answer is a command and what it printed: a number, a name or a line of output. No explanations are needed.

Commit and push `data_report.md` and your two pictures from Part 3. Do not commit the data files.

## Commands you will need

| Command | What it does |
|--|--|
| `curl -O URL` | Download a file and keep its name |
| `curl -o name "URL"` | Download a file and save it as `name`. Put the URL in quotes if it contains `?` or `&` |
| `curl -s URL` | Print what is at a URL on the screen instead of saving it (`-s` hides the progress meter) |
| `wc -c file` | Size of a file in bytes |
| `file name` | Guess what kind of file this is |
| `head`, `tail`, `wc -l`, `grep`, `cut`, `sort`, `uniq -c` | From the Unix lecture |
| `unzip name.zip -d folder` | Unpack a zip file into a folder |
| `python -m json.tool in.json out.json` | Rewrite a JSON file with indentation so that it can be read |
| `ncdump -h file.nc` | Print the header of a NetCDF file |

Most questions need one command, or a few joined with `|`.

---

## Part 1. A table: air quality monitors

AirNow is the system that collects readings from air quality monitors across North America every hour.
It publishes one file per hour. This is the file for 18:00 GMT (2 pm in New York) on June 7, 2023:

```
https://s3-us-west-1.amazonaws.com/files.airnowtech.org/airnow/2023/20230607/HourlyData_2023060718.dat
```

Each row is one measurement of one quantity at one monitor. The file has no header line. The nine columns are:

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|--|--|--|--|--|--|--|--|--|
| date | time (GMT) | site ID | site name | time zone | what was measured | units | value | agency |

1. Download the file and look at the first few lines. How many lines does it have? What character separates the columns?

2. How many different quantities are measured in the file (column 6)? Which one has the most rows?

3. How many rows are measurements of `PM2.5` (fine particles, the main pollutant in smoke)?

    ```{tip}
    Search for `'|PM2.5|'` with the bars included, so that you match column 6 and nothing else.
    ```

4. Which monitor had the highest PM2.5 in the file, and what was the reading? What was the reading at the `Queens` monitor in New York City?

5. One file is one hour. To follow a single monitor through the day you have to look in many files. This loop reads six of them without saving any, and keeps only the PM2.5 line for the Queens monitor:

    ```bash
    for hour in 12 14 16 18 20 22
    do
        curl -s https://s3-us-west-1.amazonaws.com/files.airnowtech.org/airnow/2023/20230607/HourlyData_20230607$hour.dat | grep '|Queens|' | grep '|PM2.5|'
    done
    ```

    Run it. Then change the list of hours to cover every hour from 12 to 22. In which hour was the reading highest?

---

## Part 2. Shapes: where the smoke was

Every day, analysts at NOAA look at satellite images and draw outlines around the smoke they can see.
The outlines for June 7, 2023 are here:

```
https://satepsanone.nesdis.noaa.gov/pub/FIRE/web/HMS/Smoke_Polygons/Shapefile/2023/06/hms_smoke20230607.zip
```

1. Download the file and unzip it into a folder called `hms`. List the files with their sizes in bytes.

2. One of the files is plain text. Print it. What is the name of the coordinate system?

3. Run `file` on the `.dbf` file, which holds the attribute table. How many records does it report?

4. Each outline is labeled with how thick the smoke looked: `Light`, `Medium` or `Heavy`. Count how many outlines there are of each.

    ```{tip}
    `grep -a -o Heavy file` prints the word `Heavy` once for every time it appears, even in a binary file. Count the lines.
    ```

---

## Part 3. A picture: the smoke from space

NASA's Worldview service will make a picture of any part of the Earth on any day. This address asks for the northeastern United States and eastern Canada on June 7, 2023:

```
https://wvs.earthdata.nasa.gov/api/v1/snapshot?REQUEST=GetSnapshot&TIME=2023-06-07&BBOX=36,-86,52,-64&CRS=EPSG:4326&LAYERS=VIIRS_SNPP_CorrectedReflectance_TrueColor&WIDTH=1100&HEIGHT=800&FORMAT=image/jpeg
```

`BBOX` is the box to show, given as south, west, north, east. `WIDTH` and `HEIGHT` are in pixels.

1. Download the picture as `smoke_20230607.jpg` and put it in your report (`![](smoke_20230607.jpg)`).

2. Ask for the same picture again with `FORMAT=image/png` and save it as `smoke_20230607.png`. How big is each of the two files, in bytes?

3. Make a picture of your own. Change `TIME` and `BBOX` to show a place and a day that mean something to you: your home town, a storm, a fire, a dust storm, a volcanic eruption. The layer used above goes back to late 2015. For earlier dates, back to 2000, change `LAYERS` to `MODIS_Terra_CorrectedReflectance_TrueColor`. Put the picture in your report, with the address you used.

---

## Part 4. A catalog: finding satellite data

The picture in Part 3 is only a picture. The measurements behind it are in data files, and NASA has hundreds of millions of them.
You find the ones you want by asking a catalog. This address asks NASA's catalog for every file of one satellite aerosol product (a measurement of how much haze is in the air) that covers New York on June 7, 2023:

```
https://cmr.earthdata.nasa.gov/search/granules.json?short_name=AERDB_L2_VIIRS_SNPP&temporal=2023-06-07T00:00:00Z,2023-06-07T23:59:59Z&bounding_box=-76,39,-72,42
```

1. Save the answer as `granules.json` and make a readable copy with `python -m json.tool`. How many data files (NASA calls them "granules") did the catalog find?

    ```{tip}
    Every granule has one `"time_start"` line in the readable copy.
    ```

2. For the first granule, give the time it starts, the time it ends, and its `granule_size` (which is in megabytes).

---

## Part 5. A grid: the weather that steered the smoke

Smoke goes where the wind takes it. On June 7 a slow-moving low pressure system sat over Nova Scotia, and the winds circling it carried the smoke from Quebec straight down to New York.
Meteorologists look at this with maps of the "500 hPa height": the altitude at which the air pressure is 500 hPa, which is about 5.5 km up.

NOAA has this for every day of 2023, at 17 pressure levels, in one file:

```
https://psl.noaa.gov/thredds/dodsC/Datasets/ncep.reanalysis.dailyavgs/pressure/hgt.2023.nc
```

1. Do not download it. Instead, add `.dds` to the end of the address and print the result with `curl -s`. What are the dimensions of the variable `hgt`? How many numbers is that? Each one takes 4 bytes, so how big would the data be, in megabytes?

2. We only want one level on one day. This address asks the server to cut that piece out and send it as a small NetCDF file:

    ```
    https://psl.noaa.gov/thredds/ncss/grid/Datasets/ncep.reanalysis.dailyavgs/pressure/hgt.2023.nc?var=hgt&time=2023-06-07T00:00:00Z&vertCoord=500&accept=netcdf
    ```

    Download it as `hgt500_20230607.nc`. How big is it, in bytes?

3. Print the header with `ncdump -h`. What are the units of `hgt` and of `level`? What value marks missing data?

    ```{note}
    If `ncdump` is not found, open a Python console in JupyterLab and run
    `import xarray as xr; xr.open_dataset("hgt500_20230607.nc").info()`, which prints the same header.
    ```
