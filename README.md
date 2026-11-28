## What I Did
Followed the Excel data cleaning walkthrough ([Master Data Cleaning Essentials on Excel in Just 10 Minutes](http://www.youtube.com/watch?v=jxq4-KSB_OA)) on `Data Cleaning Start.xlsx` to turn messy raw data into something clean and usable:
Made a backup copy first so I wouldn't lose the original data.
Autofit the rows and columns so nothing looked cramped or cut off.
Cleared out extra text inside parentheses (`(*)`) using Find & Replace.
Lowercased text where needed and cleaned up spacing and capitalization with `TRIM` and `PROPER`, then pasted as values and removed the extra helper columns.
Split combined columns using **Text to Columns** (splitting on `_`).
Removed duplicate rows from the table.
Filled blank cells with `NA` (`Go To Special > Blanks` + `Ctrl + Enter`) and wrapped formula calculations in `IFERROR` so error signs wouldn't pop up.
Styled the header row and turned off gridlines to tidy up how the sheet looks.
