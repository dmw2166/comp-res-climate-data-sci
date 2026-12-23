# Computing and Research Methods for Climate Data Science

## History

This website grew out of a course developed at Columbia University called _Research Computing in Earth Science_.
It was written originally by [Ryan Abernathey](https://rabernat.github.io), with significant contributions from
[Kerry Key](https://emlab.ldeo.columbia.edu/index.php/team/kerry-key/), 
[Tim Crone](https://github.com/tjcrone), and [Julius Busecke](https:www.juliusbusecke.com).
It was adapted and updated for use at the Columbia Climate School by [Dan Westervelt](https://aerosol.ldeo.columbia.edu/).

## Motivation and Scope

Computing has become an indispensable tool for nearly all climate scientists. Nearly all subdisciplines in climate now rely on aspects of data science to understand problems and evaluate solutions.

This course focuses on _data analysis_, a subset of computing in which the data already exist, e.g.from observations or from the output of a simulation, but have to be transformed into understanding.
There are many different ways to gain understanding, but most workflows often boil down to:

- read data files
- perform some analysis operations, from very simple (e.g. take the mean) to very complex (e.g. train a deep neural network)
- visualize the output in a plot
- save out some data

This course is a broad introduction to research computing and data science drawing from examples in climate science. The material is designed to be accessible for Masters Students in Climate, with no prerequisites.

This book is intended to introduce new graduate students to modern computing software, programming tools and best practices that are broadly applicable to the analysis and visualization of climate data.
This includes an introduction to Unix, Git and Github, and basic programming in the open-source Python language.
The bulk of the content is devoted to in-depth exploration of the numerical analysis and visualization packages which comprise the modern Scientific Python ecosystem, including Numpy, Scipy, Matplotlib, Pandas, Xarray, using real climate datasets.
The later chapters apply these tools to maps, climate model output from CMIP6, vector geospatial data, timeseries analysis, and climate-specific libraries.

## Learning Goals

After completing all of the material, students should have the ability to:

- Use unix commands to work with files and directories
- Navigate the JupyterHub Environment effectively
- Identify common geoscience data formats and the python packages which can load them
- Perform basic exploratory data analysis on Earth and Environmental data, distinguishing between
  - _Tabular data_: rows and columns
  - _Gridded data_: multidimensional numerical arrays
- Use visualization to enhance interpretation of data, including maps and interactive visualizations
- Construct complete, well-structured programs in Python
- Practice reproducible research through version control and Github

## Course Structure

This course is designed for one weekly meeting, with at least half of the time in lecture in which the instructor presents the week's lecture, with students typing along. The remaining time is used as "collaborative time," during which the students work on their assignments, ask questions, and interact with their peers.
A final project is an important capstone experience for a semester-long course.

The chapters appear in the order they are taught. The {doc}`schedule` shows which chapters and which assignment go with each class meeting.
The final part of the book, _Additional Topics_, is not covered in class.

## Course JupyterHub

All assignments are done on the course JupyterHub. See {doc}`jupyterhub` for how to log in, where to put your files, and how to log out.

## Using AI in This Course

Large Language Models (LLMs) such as ChatGPT, Google Gemini, Claude, etc., are rapidly changing norms in higher education. Some of what these tools provide can be useful and helpful, but overreliance on LLMs is a risk. Asking an LLM to do an assignment for you will do you a major disservice in your future career, as you will not be learning and acquiring the skills needed to succeed in a career in climate. Additionally, the LLMs are prone to mistakes. Use of LLMs is allowed in this class; however, you must cite your use of it in your assignments. Google Gemini is available for free to Columbia students and has a security and privacy policy that has been vetted and approved by the university: https://www.cuit.columbia.edu/content/google-gemini. An example of acceptable use citation might look like “Used Google Gemini to look up syntax for creating a filled contour plot”.  Unacceptable use would be copying and pasting code that you can’t explain. You are responsible for understanding and being able to explain your work.  The instructor and/or TAs reserve the right to ask you questions about your assignment if they suspect over-reliance on LLMs. If you are not understanding the code or material, that is a sign to revisit the material, ask questions, go to office hours, etc., and not to rely further on LLMs. 

```{admonition} Important!
:class: warning
Do not install any AI tool coding companion (e.g. Claude Code) directly onto our course server, chopin. Not only is this over-reliance on AI, it will degrade the computing experience for others in the class by hogging memory and CPU time. Also do not upload course materials directly to AI tools.
```

**How to use it, Socratic mode.** Default to asking the AI to *teach* you, not to *do it for you*. At the start of a working session, prime your chat with a tutor prompt. Here is an example. Feel free to adapt it as you learn what works:

```
You are acting as my Socratic Tutor for a graduate-level Climate Data Science and Research
Computing course. I am going to show you bugs or ask about Python/Xarray/Git.

Rules:
1. NEVER give me corrected code blocks or direct syntax fixes.
2. Explain the computational or data concept I am missing.
3. Ask me ONE targeted guiding question to help me find the solution myself.
```

The goal is to use AI to build understanding, not to paste solutions you can't explain.

**What AI is good at, and what it isn't.** Chat-based AI is genuinely useful for explaining error messages, suggesting matplotlib syntax, walking through an unfamiliar library API, or summarizing what a function does. It is less reliable for judging whether your scientific result is correct, picking the right analysis for *your* data, catching subtle bugs in numerical or coordinate-system code, or knowing what "looks right" for a specific geophysical field. Treat AI as a fast, broadly-read but inexperienced collaborator, useful for the syntax layer, not a substitute for your own scientific judgment.
