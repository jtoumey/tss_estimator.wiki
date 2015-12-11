Git commands to compare versions:

    # uncommited file to HEAD
    git diff <path>

    # uncommited file to before last commit
    git diff HEAD^ -- <path>

    #last commit to before last commit
    git diff HEAD^ HEAD -- <path>

    #difference between HEAD and n-th grandparent
    git diff HEAD~n HEAD -- <path>

    #Another cool feature is whatchanged command
    git whatchanged -- <path>

[Source.](http://stackoverflow.com/questions/1303315/comparing-changes-in-commits-to-the-current-file-by-git)