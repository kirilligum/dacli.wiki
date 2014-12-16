Welcome to the duckly wiki!


This project is about command line data analysis rather than just a set of written tools. I'll put here useful comman line commands. Later, I will organize them into a reference manual.

get the index of the column with a specific name to be used in other commands within `$(...)`:

    head -n1 data.csv| tr , ' '| cat -n |grep target| cut -f1


 