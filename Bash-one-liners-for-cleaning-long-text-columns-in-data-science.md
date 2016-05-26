Get your data into a tsv file or a separate file for each column if you want to increase the speed. 

I'll present to you filtering and accumulating one-liners that help you to explore the data and find special cases.

first, get the column you need; for example, the second one:

    cut -f5
note, to convert csv file to tsv, you can use `tr , '\t'`.
