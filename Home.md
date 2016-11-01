
#PyDate

##Overview

PyDate consists of two programs: Get_Emails and Display_Emails 

Get_Emails establishes a connection to the GMail IMAP server, retrieves emails from the server, parses the emails for one that contain information about dates/times, and saves the target emails to a database

Display_Emails is used to print, delete, and search for emails stored in the database

Program will create a file in the directory program is run called Emails.db

##Usage

`python Get_Emails.py`

- Run first to populate database

`python Display_Emails.py`

- Run to examine data stored in database