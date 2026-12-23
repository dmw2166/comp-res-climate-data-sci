# Assignment: Files, Git, and Github

This assignment uses the {doc}`Git <../lectures/environment/intro_to_git>` and {doc}`Markdown <../lectures/environment/intro_to_markdown>` lectures.

## Create a Dummy Resume Repository

Use JupyterLab to launch a terminal and use the terminal to do the following tasks:

1. Create a new directory called `resume` within your home directory
2. Create an empty file within this directory called `Readme.md`

Now use JupyterLab to edit the file:

1. Navigate to the directory in the file browser
1. Open `Readme.md` in the text editor
1. Open `Readme.md` in Markdown Preview (right-click in the editor and choose "Show Markdown Preview")
1. Arrange these files side-by-side so you can see your document rendered
1. Edit the file in the editor. Add the following information:

    1. Top level heading with your name
    1. An image. It can be a photo of you or, if you prefer, a photo of your spirit animal. If the image is a file, drag it into the `resume` directory in the JupyterLab file browser.
    1. Secondary heading entitled "Education"
    1. A list of schools you attended, hyperlinked to the websites of those institutions

1. Save the file
    
Now go back to the terminal and do the following:

1. Initialize a new git repository in the `resume` directory
1. Add the `Readme.md` file to the repository (and the image file, if you used one)
1. Create a new commit with a commit message
1. Check the git log to see your commit history
1. Go to GitHub and create a [new public repository](https://github.com/new) entitled `resume`
1. Push your local resume repository to GitHub following the instructions.
1. View your online resume at `http://github.com/<your github username>/resume`

Finally, go back to the editor and add a new subsection called "Professional Interests" to your `Readme.md` file. Update your local git repository and push your changes to GitHub. Verify that the remote repository is updated.

To "hand in" this part of the assignment, put a link to your assignments repository in Courseworks (see next part).


## Create your Assignments Repository

Now that you know how to create a git repository, you should create your assignments repository.

- Clone the assignments repository that you created on GitHub in the first class onto chopin. (If you have not made one yet, create a new repository on GitHub now and then clone it.)
- Create a `Readme.md` markdown file that contains your name and a link to your "resume" repo.
- Add the file and make your first commit
- Make a folder called `unix` inside the repository and copy your `answers.txt` from the Unix assignment into it. Add it and commit it.
- Push your repository to GitHub
- On GitHub, go to "settings" -> "collaborators" and add the instructor and both teaching assistants, if you haven't already done so:
    - Prof. Westervelt: `dmw2166`
    - Emily Han (teaching assistant): `enh2134`
    - Milind Kudapa (teaching assistant): `milindkudapa`
- Push new commits to this repository whenever you are ready to hand in your assignments
