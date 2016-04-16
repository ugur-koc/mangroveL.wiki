Coreuilts is a project which can be installed thru conventional `configure` `make` `make install` steps.
We can run `scan-build` for such a project as follows;

    scan-build ./configure
    scan-build make

Then we get 41 warnings. Here I am going to explain my efforts on one of them;

    Division by zero in src/yes.c main function line 98

To reduce this file I have following interestingness script;

    #!/bin/bash
    src_dir="/Users/ugurmeryem/coreutils-8.25";
    cp yes.c $src_dir/src/;
    rm $src_dir/tmp;
    cd $src_dir && scan-build make > tmp 2>&1;
    var=$(cat /Users/ugurmeryem/coreutils-8.25/tmp);
    if [[ "$var" == *"Error 1"* ]]; then
       exit 1;
    fi
    if [[ "$var" != *": warning: Division by zero"* ]]; then
       exit 1;
    fi
    if [[ "$var" != *"size_t lines = BUFSIZ "* ]]; then
        exit 1;
    fi
    exit 0;

In this script first 4 lines are necessary because when we call creduce it copies the source file to be reduced to another temporary directory, performs the transformations in there, and call our interestingness script from there.
In our interestingness script we call the normal `make` routine of the project to check wheater the modified `yes.c` file still contains the warning. So, before we run `make` we copy the modified file from the temporary directory to the src directory of coreutils. 

It does not work however! With the current approach, we end up with having an empty file; somehow creduce gets `0` returns by our interestingness script. When I run the script manually I get `1`! Because, the `make` does not accept empty `yes.c` file for compilation and produce an error.

So This problem is not specific to coreutils project or `yes.c` file. Maybe we should modify creduce to make it work on the original directory instead of copying the file to a temporary directory. Or any other suggestions?

***Update***

I simplfied interestingness test script a litte;

    cd /Users/ugurmeryem/coreutils-8.25;
    var=$(rm src/yes.o 2>&1 | cat);
    var=$(scan-build make 2>&1 | cat);
    
    if [[ "$var" == *"Error"* ]]; then
    #does not compile
       exit 1;
    fi
    
    if [[ "$var" != *": warning: Division by zero"* ]]; then
    #warning goes away
       exit 1;
    fi
    
    if [[ "$var" != *"size_t lines = BUFSIZ "* ]]; then
    #warning goes away
        exit 1;
    fi
    
    exit 0;

It turned out that creduce itself copies the modified file from temporary dir to the original dir. My problem was calling creduce from /Users/ugurmeryem/coreutils-8.25
while the file to-be-reduced was in /Users/ugurmeryem/coreutils-8.25/src
it just does not work! I think it is a bug in creduce.

Anyways for the sake of experiments, I will call creduce from where the file to-be-reduced is.