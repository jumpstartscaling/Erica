# Subsystem traces  /  Erica

## Convert SQLite rows to dictionaries

The conversion preserves column names while making SQLite rows available as dictionaries.

[Source at line 61](https://github.com/jumpstartscaling/Erica/blob/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend/db.py#L61-L61) · [Machine evidence](https://github.com/jumpstartscaling/Erica/blob/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend/db.py#L57) · [Explanation basis](https://github.com/jumpstartscaling/Erica/blob/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend/db.py#L60)

The iterable converter checks for sqlite3.Row before copying its key and value pairs.

The source establishes a candidate operation. Its running consumer and revision have not been verified.

