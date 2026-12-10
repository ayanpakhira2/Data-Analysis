# Data-Analyst-Internship-Netflix-Data-Cleaning-Task-1
Excel
## Summary of Changes
1. **Column Headers:** Verified clean, uniform lowercase `snake_case` headers with Filters and Freeze Panes enabled.
2. **Duplicate Check:** Ran **Data → Remove Duplicates** across all columns and on `show_id` — confirmed **0 duplicates** across all `7,787` titles.
3. **Missing Values (`3,621` of `3,631` raw blanks resolved):**
   - `director` (`2,389`), `cast` (`718`), and `country` (`507`) → filled with `"Unknown"`
   - `rating` (`7`) → filled with `"Not Rated"`
   - `date_added` (`10`) → kept blank to avoid fabricating dates
4. **Text & Whitespace Cleaning:** Used `TRIM(CLEAN(...))` to remove leading, trailing, and extra internal spaces (fixing 88 leading-space rows in `date_added` and extra spaces in `title`, `cast`, and `description`) and standardized `rating` to uppercase.
5. **Date Formatting:** Converted `date_added` text strings into true Excel dates using `DATEVALUE()` and formatted them consistently as **`dd-mm-yyyy`**.
6. **Data Types & Helper Columns:** Verified `release_year` as integer (`1925`–`2021`) and created `year_added`, `month_added`, `duration_value`, `duration_unit` (`min` / `season`), and `primary_country` for downstream analysis.

## Dataset Source
[Netflix Movies and TV Shows (TidyTuesday / Kaggle mirror


<img width="716" height="309" alt="Screenshot 2026-12-10 125601" src="https://github.com/user-attachments/assets/7fc7c987-c0ba-44de-9623-b5ea68210e9d" />
<img width="709" height="266" alt="Screenshot 2026-12-10 125708" src="https://github.com/user-attachments/assets/09550f88-d576-49e5-b88a-05abc59071c5" />


