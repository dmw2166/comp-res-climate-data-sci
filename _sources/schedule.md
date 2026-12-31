# Course Schedule

This page maps each class meeting to the chapters of this book and to the assignment posted that week.
It also shows which classes start with a quiz.
Dates and due dates for the current term are on CourseWorks.

Review the chapters listed for a class alongside that week's lecture.

| Class | Topic | Chapters | Assignment posted |
|:-----:|-------|----------|-------------------|
| 1 | Introduction: what are data science and big data, and why research computing matters; JupyterLab | (slides, on CourseWorks), {doc}`JupyterLab <lectures/environment/intro_to_jupyterlab>` | None. In class: sign up for GitHub |
| 2 | The Unix shell | {doc}`Unix <lectures/environment/intro_to_unix>`, {doc}`Unix for Data Files <lectures/environment/unix_data_files>` | {doc}`Unix <assignments/intro_unix>` |
| 3 | Git, GitHub and Markdown | {doc}`Git <lectures/environment/intro_to_git>`, {doc}`Markdown <lectures/environment/intro_to_markdown>` | {doc}`Files, Markdown, and Git <assignments/files_markdown_git>` |
| 4 | All about data: climate data types, formats, and access | {doc}`All About Data <lectures/data>` | {doc}`Data formats and access <assignments/data_problems>` |
| 5 | **Quiz 1** at the start of class. Python fundamentals: data structures, loops, functions, classes | {doc}`Python Fundamentals <lectures/core_python/python_fundamentals>`, {doc}`Functions and Classes <lectures/core_python/functions_classes>`, {doc}`Organization and Packaging <lectures/core_python/organization_and_packaging>` | {doc}`Python basics and functions <assignments/python_basics_and_functions>` |
| 6 | NumPy and a first look at Matplotlib | {doc}`NumPy and Matplotlib <lectures/basic_scipy/numpy_and_matplotlib>` | {doc}`NumPy and Matplotlib <assignments/numpy_matplotlib>` |
| 7 | More Matplotlib: subplots, labels, customization | {doc}`More Matplotlib <lectures/basic_scipy/more_matplotlib>` | {doc}`More Matplotlib <assignments/more_matplotlib>` |
| 8 | Pandas, part 1: DataFrames, reading files, resampling | {doc}`Pandas <lectures/pandas/pandas_intro>`, {doc}`Pandas Fundamentals <lectures/pandas/basic_pandas>` | {doc}`Pandas fundamentals <assignments/basic_pandas>` |
| 9 | **Quiz 2** at the start of class. Pandas, part 2: groupby, merging, plotting | {doc}`Pandas Groupby <lectures/pandas/pandas_groupby>` | {doc}`Pandas groupby <assignments/pandas_groupby>` |
| 10 | Gridded data: Xarray fundamentals | {doc}`Xarray <lectures/xarray/xarray_intro>`, {doc}`Xarray Fundamentals <lectures/xarray/xarray>` | {doc}`Xarray fundamentals <assignments/basic_xarray>`; final project description (see {doc}`Final Projects <projects>`) |
| 11 | More Xarray and maps: interpolation, groupby, map projections | {doc}`Xarray, part 2 <lectures/xarray/xarray-part2>`, {doc}`Maps with Cartopy <lectures/mapping_cartopy>`, {doc}`Xarray Tips and Tricks <lectures/xarray/xarray_tips_and_tricks>` | {doc}`More Xarray <assignments/more_xarray>`; practice: {doc}`Maps <assignments/cartopy>` |
| 12 | **Quiz 3** at the start of class. Climate model data: CMIP6 | {doc}`Model Output <lectures/models/intro_models>`, {doc}`CMIP6 <lectures/models/cmip>` | Practice: {doc}`CMIP6 <assignments/cmip>` |
| 13 | Climate-specific libraries, vector geospatial data, and timeseries analysis | {doc}`xclim, xesmf, and MetPy <lectures/climate_libraries>`, {doc}`GeoPandas and Timeseries <lectures/geopandas_timeseries>` | Practice: {doc}`Climate Libraries, GeoPandas, and Timeseries <assignments/climate_libraries_geopandas>`; final project work time |
| 14 | Final project presentations | {doc}`Final Projects <projects>` | |

## Quizzes

There are three short quizzes, taken on paper at the start of class. Each takes about 30 minutes.

| Quiz | Class | Covers |
|:----:|:-----:|--------|
| 1 | 5 | Unix and Git |
| 2 | 9 | Python, NumPy and Pandas |
| 3 | 12 | Pandas groupby and Xarray |

Each question shows a command or a few lines of code that do not do what they should, and you choose the fix from a list of options.
You will not have to write code or memorize syntax.
No laptops, phones or other devices are allowed during a quiz.

The quizzes follow the assignments closely, so doing the assignments yourself is the best preparation.

## Late assignments

Each student has 5 days of "no questions asked" extensions to use on any assignments during the semester.
Extensions are counted in whole days, so an assignment turned in one minute late uses one day. Weekends do not count.
When you use extension days, email the instructor and the TAs with "Late Assignment Submission" in the subject line.

Once the 5 days are used up, a late assignment loses 15% for each 24 hours it is late, not including weekends.

Medical or family emergencies and extended professional obligations are handled separately from the 5 days. Contact the instructor and the TAs as soon as you can.

## Chapters not covered in class

The last part of the book, *Additional Topics*, is not taught in class and nothing in the assignments depends on it.
It is there if you want to go further:

- {doc}`lectures/models/regridding` and {doc}`lectures/models/xgcm` go deeper into working with model output on its native grid.
- {doc}`lectures/dask/intro` and {doc}`lectures/dask/dask_arrays` cover parallel computing for datasets that do not fit in memory.
