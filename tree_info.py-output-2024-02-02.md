The following table was made using the code in [archeology](https://github.com/glenn-horton-smith/searchingfornues/tree/archeology/archeology) as follows:

<pre>
$ sqlite3 < archeology/create_tables.sql
$ time python3.8 archeology/make_table.py fill_db_tables archeology/TTree-making-files.txt

real	0m7.095s
user	0m0.979s
sys	0m0.440s

$ python3.8 archeology/make_table.py write_html_table treeinfo.db
</pre>

The resulting table can be see at [this link](https://www.phys.ksu.edu/personal/gahs/MicroBooNE/treeinfo.html). (I did not embed the file here because github wiki constrains it too much.)

Note the links in the table will bring up the current version of whatever is in https://github.com/ubneutrinos/searchingfornues/blob/v30genie/. Since v30genie is a branch and not a tag, if you want to see what was actually in that branch as of 2024-02-02 you should check the commit date on the file.

A CSV spreadsheet with the same information can be made using `python3.8 archeology/make_table.py write_csv_table treeinfo.db`. See that at
[this link](https://www.phys.ksu.edu/personal/gahs/MicroBooNE/treeinfo.csv).
