**gamelib.sqlite**

a _game table_ with:
- **title** varchar(255)
- **titleID** int
- **platform** another table
- **date_added** date
- **date_finished** date
- **status** another table

a _platform table_ with:
- **platform** varchar(255)
- **platformID** int
- **logo_path** varchar(1024)

a _status table_ with:
- **status** varchar(255)
- **statusID** int
