## How to use Git 

[This is a good video to watch](https://www.youtube.com/watch?v=U8GBXvdmHT4)

### Fork the repository (You should only need to do this once)

A _fork_ is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project.

To fork a repository:

1. Navigate to the repository on GitHub
2. In the top-right corner of the page, click Fork.

This will create a copy of the repository on your personal dashboard.

### Clone the repository (You should only need to do this once)

Open the command line and run the following command:

<pre> git clone https://github.com/jpherkness/SharedSpace.git</pre>

This creates a local copy of the repository.

### Branches
Branches are separate copies of the project.

The primary branch is called the **master** branch.

**If you want to add a single feature to the project, you should create a new branch.**

To do so, run the following command in the command line:

<pre> git branch [branch-name] </pre>

Now we need to change to that branch. To do this run the following command:

<pre> git checkout [branch-name] </pre>

Now you can make changes

### Great, you made a change!

After you make any changes, you need to add and commit them. 

To do so, execute the following commands:

<pre> git add [file-to-add] <br> git commit -m "Commit message" </pre>

### Pull Request

To combine your code with the master branch, you will need to submit a pull request.
A pull request will allow the owner to merge the two projects together.

To do so:

1. navigate to the repository (either online or on the client)
2. select the branch you wish to merge
3. select pull request
4. discuss the changes
5. wait

The owner will review the request and the changes and decide whether or not to merge