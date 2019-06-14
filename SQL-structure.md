**gamelib.db**

a _games table_ with:
- **Title** varchar(255)
- **TitleID** int
- **Platform** another table
- **Date added** date
- **Date finished** date
- **Status** another table

a _platform table_ with:
- **Platform** varchar(255)
- **PlatformID** int
- **LogoPath** varchar(1024)

a _status table_ with:
- **Status** varchar(255)
- **StatusID** int
