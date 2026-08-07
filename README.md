# Linux Commands & Bash Examples (Ubuntu Server)

A concise collection of practical Linux terminal commands and short workflows shown as a recorded shell session. Useful for beginners and data-engineering tasks (file preparation, text processing, permissions, scheduling).

## What’s included
- A recorded interactive session demonstrating:
  - Creating directories and files
  - Inspecting files (cat, head, tail)
  - Searching/filtering (grep, awk, sed)
  - Sorting and counting (sort, cut, uniq, wc)
  - File operations and permissions (cp -p, chmod, chmod -R)
  - Scheduling with cron (crontab -e / crontab -l)
  - Redirecting errors (2>/dev/null)

## Example workflow
1. Create a working tree:
   mkdir linux_test && cd linux_test
   mkdir raw processed logs
2. Add or edit a CSV: nano raw/employees.csv
3. Inspect and filter:
   head -n 3 raw/employees.csv
   tail -n +2 raw/employees.csv | wc -l
   grep "IT" raw/employees.csv
   awk -F',' '$5 == "Azerbaijan"' raw/employees.csv
4. Clean and transform:
   sed 's/Germany/DE/' raw/employees.csv > processed/employees_clean.csv
5. Permissions and archive-ready layout:
   chmod -R 750 processed logs
   cp -p raw/employees.csv logs/
6. Schedule a simple job:
   (crontab -e) → 0 1 * * * wc -l linux_test/raw/employees.csv >> linux_test/logs/linecount.log
