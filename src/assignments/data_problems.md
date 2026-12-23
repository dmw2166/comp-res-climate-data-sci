# Assignment: Data Formats and Access

On June 7, 2023, smoke from wildfires in Quebec drifted south over the northeastern United States.
The sky over New York City turned orange, and for a few hours the city had the worst air quality of any major city in the world.

In the {doc}`lecture <../lectures/data>` we followed Hurricane Sandy through five datasets, each a different kind of data.
In this assignment you do the same for the smoke.
You will fetch five real datasets, work out what is in each one, and use them to describe what happened that day.

| Part | What it shows | Kind of data | Format | Provider |
|:--:|--|--|--|--|
| 1 | Air pollution measured on the ground, hour by hour | Table | Delimited text | EPA AirNow |
| 2 | Where analysts saw smoke | Shapes (vector) | Shapefile | NOAA Hazard Mapping System |
| 3 | The smoke seen from space | Image (raster) | JPEG and PNG | NASA |
| 4 | Which satellite data files cover New York that day | Nested records | JSON | NASA |
| 5 | The weather pattern that steered the smoke | Grid (array) | NetCDF | NOAA Physical Sciences Laboratory |

**No Python is needed.** Everything is done in a terminal on the course JupyterHub with commands from the Unix lecture and the data lecture.

## What to hand in

Make a folder called `data_formats` in your assignments repository and work in it. Hand in three things by pushing them to GitHub:

1. `data_report.md`: your answers, written in Markdown, with a heading for each part. For every question whose answer comes from a command, show the command as well as the answer.
2. `smoke_20230607.jpg` and the picture you make yourself in Part 3, both shown in your report.
3. `get_data.sh`: a script that downloads every data file used here (Part 7).

Do not commit any other data file. Part 7 shows how to keep them out of Git.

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
| `strings file` | Print whatever readable text is inside a binary file |
| `python -m json.tool in.json out.json` | Rewrite a JSON file with indentation so that it can be read |
| `ncdump -h file.nc` | Print the header of a NetCDF file |

Most questions need one command, or a few joined with `|`.

---

## Part 1. A table: air quality monitors

AirNow is the system that collects readings from air quality monitors across North America every hour.
It publishes one file per hour. This is the file for 18:00 on June 7, 2023:

```
https://s3-us-west-1.amazonaws.com/files.airnowtech.org/airnow/2023/20230607/HourlyData_2023060718.dat
```

1. Download the file and look at the first few lines. How many lines does it have? What character separates the columns?

2. Nothing in the file says what the columns mean. The description is in a separate document, the [Hourly Data Fact Sheet](https://docs.airnowapi.org/docs/HourlyDataFactSheet.pdf). Use it to list what each of the nine columns holds. In what time zone are the date and time, and what time was 18:00 on the clock in New York?

3. Each row is one measurement of one quantity at one monitor. How many different pollutants and weather variables are in the file? Which has the most rows? How many rows are measurements of `PM2.5` (fine particles, the main pollutant in smoke)?

    ```{tip}
    The sixth column holds the name of what was measured, and `cut -d'|' -f6` pulls it out.
    To keep only the PM2.5 rows, search for `'|PM2.5|'` with the bars included, so that you match that column and nothing else.
    ```

4. Which monitor in the whole file had the highest PM2.5, and what was the reading? Which monitor in New York City was highest? The US health standard for PM2.5, averaged over a day, is 35 µg/m³. How many times higher was the New York City reading?

5. Now look at the *lowest* PM2.5 readings. What is strange about them? Find what the fact sheet says about this. If you were calculating an average, would you delete these rows? Explain your reasoning.

6. One file is one hour. To follow a single monitor through the day you have to look in many files. This loop reads six of them without saving any, and keeps only the PM2.5 line for the Queens monitor:

    ```bash
    for hour in 12 14 16 18 20 22
    do
        curl -s https://s3-us-west-1.amazonaws.com/files.airnowtech.org/airnow/2023/20230607/HourlyData_20230607$hour.dat | grep '|Queens|' | grep '|PM2.5|'
    done
    ```

    Run it, then change the list of hours to find the hour with the highest reading. Describe in two or three sentences what happened in Queens that afternoon, giving times as they were on the clock in New York.

7. The fact sheet calls these data "preliminary". What does that mean, and where does it say you should go for the official record?

---

## Part 2. Shapes: where the smoke was

Every day, analysts at NOAA look at satellite images and draw outlines around the smoke they can see.
The outlines for June 7, 2023 are here:

```
https://satepsanone.nesdis.noaa.gov/pub/FIRE/web/HMS/Smoke_Polygons/Shapefile/2023/06/hms_smoke20230607.zip
```

1. Download the file and unzip it into a folder called `hms`. List the files with their sizes. In one line each, say what each file is for.

2. One of the files is plain text. Print it. What coordinate system are the outlines in?

3. Run `file` on the `.dbf` file. How many records does it report? What is one record, in this dataset?

4. Run `strings -n 3` on the `.dbf` file and look at the first six lines. (`-n 3` asks for any run of three or more readable characters.) What are the names of the columns in the attribute table? One of the values looks like `2023158 1310`. What do you think it means? (June 7 is the 158th day of the year.)

5. Each outline is labeled with how thick the smoke looked: `Light`, `Medium` or `Heavy`. Count how many outlines there are of each.

    ```{tip}
    `grep -a -o Heavy file` prints the word `Heavy` once for every time it appears, even in a binary file. Count the lines.
    ```

6. Name one thing these outlines can tell you that the monitors in Part 1 cannot, and one thing the monitors can tell you that the outlines cannot.

---

## Part 3. A picture: the smoke from space

NASA's Worldview service will make a picture of any part of the Earth on any day. This address asks for the northeastern United States and eastern Canada on June 7, 2023:

```
https://wvs.earthdata.nasa.gov/api/v1/snapshot?REQUEST=GetSnapshot&TIME=2023-06-07&BBOX=36,-86,52,-64&CRS=EPSG:4326&LAYERS=VIIRS_SNPP_CorrectedReflectance_TrueColor&WIDTH=1100&HEIGHT=800&FORMAT=image/jpeg
```

`BBOX` is the box to show, given as south, west, north, east. `WIDTH` and `HEIGHT` are in pixels.

1. Download the picture as `smoke_20230607.jpg` and open it in JupyterLab by double-clicking it in the file browser. Put it in your report (`![](smoke_20230607.jpg)`). Describe what you see. Where is the smoke, and where does it seem to be coming from? What is the large white swirl?

2. Change the date to get the pictures for June 5, 6 and 8. On which days can you see the smoke clearly? What makes it hard to see on the others?

3. Ask for the June 7 picture again with `FORMAT=image/png`. How big is each file, in bytes? The two pictures have the same number of pixels, so why is one so much larger?

4. Now make a picture of your own. Change `TIME` and `BBOX` to show a place and a day that mean something to you: your home town, a storm, a fire, a dust storm, a volcanic eruption. The layer used above goes back to late 2015. For earlier dates, back to 2000, change `LAYERS` to `MODIS_Terra_CorrectedReflectance_TrueColor`. Put the picture in your report, with the address you used and a sentence about what it shows.

5. Suppose you wanted to know how many micrograms of smoke were in each cubic meter of air over New York. Could you work that out from this picture? What does a picture store, and what would you need instead?

---

## Part 4. A catalog: finding satellite data

The picture in Part 3 is only a picture. The measurements behind it are in data files, and NASA has hundreds of millions of them.
You find the ones you want by asking a catalog. This address asks NASA's catalog for every file of one satellite aerosol product (a measurement of how much haze is in the air) that covers New York on June 7, 2023:

```
https://cmr.earthdata.nasa.gov/search/granules.json?short_name=AERDB_L2_VIIRS_SNPP&temporal=2023-06-07T00:00:00Z,2023-06-07T23:59:59Z&bounding_box=-76,39,-72,42
```

1. Save the answer as `granules.json` and make a readable copy with `python -m json.tool`. Open the readable copy in JupyterLab. How is the file organized? How many data files (NASA calls them "granules") did the catalog find?

2. For the first granule, find the time it starts and ends, its size, and the address it can be downloaded from. The size has no units in the file. What do you think they are?

3. Try to download that first granule with `curl -L -O` followed by its address. Then look at what you got, with `wc -c`, `file` and `cat`. What happened, and why? (You do not need to fix it.)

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

    Download it as `hgt500_20230607.nc`. How big is it? Roughly what fraction is that of your answer to question 1?

3. Print the header with `ncdump -h`. What are the units of `hgt` and of `level`? What value marks missing data? What does the `platform` attribute say, and what does that tell you about where these numbers come from?

    ```{note}
    If `ncdump` is not found, open a Python console in JupyterLab and run
    `import xarray as xr; xr.open_dataset("hgt500_20230607.nc").info()`, which prints the same header.
    ```

4. Look at the `title` in the global attributes. Something about it is wrong. What is it? Now run `ncdump -t -v time hgt500_20230607.nc` and look at the last few lines. Which do you believe, and what is the lesson?

---

## Part 6. Scout a dataset for your final project

Your {doc}`final project <../projects>` needs a dataset, and now is a good time to start looking.
Find one dataset that you might use. It can come from the list of archives at the end of the lecture or from anywhere else, as long as it is about climate, weather or the environment. It does not commit you to anything.

Write a short "data card" for it in your report, with these headings:

- **Name and provider**
- **What it measures**, and how (station, satellite, reanalysis, model)
- **Kind of data and format** (table, grid, vector or raster; CSV, NetCDF and so on)
- **Coverage**: what region, what years, how often, at what resolution
- **Size**: of one file, and roughly of the whole dataset
- **How to get it**: download, API, OPeNDAP or cloud storage, and whether you need an account. Give the address of one file, or the command that fetches it.
- **Where the metadata are**
- **License and citation**: what you are allowed to do with it, and how the provider asks to be cited. If it has a DOI, give it.
- **One question** you could try to answer with it

If you can download one file without an account, do it and show the output of `file`, and of `head -5` (for text) or `ncdump -h` (for NetCDF).

---

## Part 7. Make it reproducible

1. Write a shell script, `get_data.sh`, that downloads every file you used in Parts 1 to 5: the AirNow file, the smoke outlines (unzipped into `hms`), the June 7 picture, `granules.json` and the 500 hPa file. Put a comment above each command saying what the file is.

2. Test it. Make an empty folder somewhere else, copy the script into it, run it with `bash get_data.sh`, and check that all the files arrive.

3. Git should hold your report, your two pictures and your script, and not the data. Create a file called `.gitignore` in your `data_formats` folder containing these four lines. Git will then ignore any file that matches them:

    ```
    *.dat
    *.zip
    *.nc
    hms/
    ```

    Add `granules.json` and your readable copy of it to the list as well.

4. Commit `data_report.md`, `get_data.sh`, `.gitignore` and your two pictures, and push. Run `git status` first and check that no data file is about to be committed. Then open your repository on GitHub and check that the report displays properly, pictures included.
