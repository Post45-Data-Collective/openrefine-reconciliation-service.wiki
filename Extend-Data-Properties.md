This document lists all available properties that can be retrieved when extending data from reconciled records. These properties are available in OpenRefine's "Add columns from reconciled values" feature.

---

## Library of Congress (id.loc.gov)

**Type:** `LC_Work_Id`

Properties available for extending Library of Congress work records:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `URI` | Work URI | The Library of Congress URI for the work |
| `ISBN` | ISBN | International Standard Book Numbers |
| `LCCN` | LCCN | Library of Congress Control Numbers |
| `OCLC` | OCLC | OCLC numbers associated with the work |
| `subjects` | Subject Headings | Library of Congress Subject Headings (LCSH) |
| `genres` | Genres | Genre/form terms |
| `title` | Most Common Title | The most commonly used title for the work |

---

## Google Books

**Type:** `Google_Books`

Properties available for extending Google Books records:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `ISBN` | ISBN | International Standard Book Numbers |
| `description` | Description | Book description/summary |
| `pageCount` | Page Count | Number of pages |
| `language` | Language | Language code of the book |
| `title` | Most Common Title | The book title |

---

## VIAF Personal Names

**Type:** `VIAF_Personal`

Properties available for extending VIAF personal name authority records:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `wikidata` | Wikidata | Wikidata entity ID linked to this person |

---

## VIAF Titles

**Type:** `VIAF_Title`

Properties available for extending VIAF title records:

*No extend properties currently available for VIAF titles.*

---

## OCLC WorldCat

**Type:** `OCLC_Record`

Properties available for extending WorldCat bibliographic records:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `isbn_cluster` | ISBN Cluster | All ISBNs in the cluster |
| `title` | Most Common Title | The most commonly used title |
| `dewey` | Dewey (DDC) | Dewey Decimal Classification numbers |
| `work` | Work ID | OCLC Work identifier |
| `lcc` | Library of Congress Classification | LCC call numbers |
| `OCLC` | OCLC | OCLC control numbers |
| `subjects` | Subject Headings | Subject headings |
| `format` | Genres | Format/genre information |
| `language` | Language | Language codes |
| `LCCN` | LCCN | Library of Congress Control Numbers |

---

## HathiTrust

**Type:** `HathiTrust`

Properties available for extending HathiTrust records:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `hdl` | Volume Handles | Handle.net identifiers for individual volumes |
| `OCLC` | OCLC Numbers | OCLC control numbers |
| `ISBN` | ISBN Numbers | International Standard Book Numbers |
| `LCCN` | LCCN Numbers | Library of Congress Control Numbers |
| `thumbnail` | Thumbnail URL | URL to cover/thumbnail image |
| `pub_date_early` | Earliest Publication Date | Earliest publication date in cluster |
| `pub_date_late` | Latest Publication Date | Latest publication date in cluster |
| `title` | Most Common Title | The most commonly used title |

---

## Open Library

**Type:** `OpenLibrary_Title`

Properties available for extending Open Library work records:

### Work-Level Properties

These come from the Open Library work record:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `description` | Description | Work description/summary |
| `subjects` | Subjects | Subject tags |
| `subject_places` | Subject Places | Places mentioned in the work |
| `subject_people` | Subject People | People mentioned in the work |
| `subject_times` | Subject Times | Time periods covered |
| `first_publish_year` | First Publish Year | Year of first publication |
| `covers` | Cover IDs | Open Library cover image IDs |
| `edition_count` | Edition Count | Number of editions |
| `title` | Title | Work title |

### Edition-Level Properties

These are aggregated from all editions of the work:

| Property ID | Display Name | Description |
|-------------|--------------|-------------|
| `isbn_13` | ISBN 13 | 13-digit ISBNs from all editions |
| `isbn_10` | ISBN 10 | 10-digit ISBNs from all editions |
| `pagination` | Pagination | Page counts from editions |
| `publishers` | Publishers | All publishers across editions |
| `oclc_numbers` | OCLC Numbers | OCLC numbers from all editions |
| `lc_classifications` | LCC Classifications | Library of Congress call numbers |
| `dewey_decimal_class` | Dewey Decimal Class | Dewey classifications |
| `identifiers.amazon` | Amazon ID | Amazon ASINs |
| `identifiers.better_world_books` | Better World Books ID | Better World Books identifiers |

---

## Common Identifiers Across Sources

Several identifier types appear across multiple data sources:

| Identifier | Sources |
|------------|---------|
| ISBN | LC, Google Books, WorldCat, HathiTrust, Open Library |
| OCLC | LC, WorldCat, HathiTrust, Open Library |
| LCCN | LC, WorldCat, HathiTrust |
| Dewey/DDC | WorldCat, Open Library |
| LCC | WorldCat, Open Library |
| Subjects | LC, WorldCat, Open Library |

---

## Usage in OpenRefine

To extend data in OpenRefine:

1. Reconcile your data against one of the supported services
2. Click the column menu → "Add columns from reconciled values"
3. Select the properties you want to add
4. OpenRefine will fetch the data for all reconciled rows

The "Extend Data Behavior" setting (see [Configuration](configuration.md)) controls whether multiple values are returned as:
- **Row mode**: Each value in a separate row
- **Join mode**: All values in one cell, pipe-delimited
