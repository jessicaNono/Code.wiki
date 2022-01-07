# Welcome to the Code wiki!


###  Create an SSH user on Ubuntu who only has permission to access specific folders

* adduser --home /restricted/directory username

* chown username:username /restricted/directory

* chmod -R a=rX /restricted/directory (user can only read)


