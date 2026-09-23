🔹 3. File Viewing & Searching

View the first 10 lines
head file.txt
View the last 10 lines
tail file.txt
View the last 50 lines
tail -50 file.txt
Continuously monitor a log file
tail -f /var/log/messages
On systems using systemd:
journalctl -f
5. Search for a word
grep "error" application.log
6. Case-insensitive search
grep -i "error" application.log
7. Search recursively
grep -r "error" /var/log/
8. Display matching line numbers
grep -n "error" application.log
9. Find a file by name
find / -name "test.txt" 2>/dev/null
10. Find files larger than 100 MB
find / -type f -size +100M 2>/dev/null

Yes. Since File Viewing & Searching is your weak area, don't just memorize head, tail, grep, and find. Practice them through real DevOps-style problems.

Below is a structured hands-on lab. I’m giving the problems first, followed by the expected command/solution so you can practice and then check yourself.

🐧 Linux File Viewing & Searching — Hands-On Lab
Environment: Amazon Linux / RHEL / CentOS / Ubuntu
Level: Basic → Intermediate → DevOps Troubleshooting

Part 1 — Create Your Practice Environment
First create your own lab so you don't have to work directly with production/system logs.

mkdir -p ~/linux-search-lab/{logs,app,backup,data}
cd ~/linux-search-lab
Create a realistic application log:

cat > logs/application.log <<'EOF'
2026-09-15 09:00:01 INFO Application started
2026-09-15 09:01:12 INFO Database connection successful
2026-09-15 09:02:33 INFO User login successful
2026-09-15 09:03:45 WARNING High memory usage detected
2026-09-15 09:04:21 INFO API request received
2026-09-15 09:05:10 ERROR Database connection failed
2026-09-15 09:05:15 ERROR Database timeout
2026-09-15 09:06:30 INFO Database connection restored
2026-09-15 09:07:12 WARNING API response time is high
2026-09-15 09:08:45 INFO Application running
2026-09-15 09:09:10 ERROR Payment service failed
2026-09-15 09:10:30 INFO Payment service recovered
2026-09-15 09:11:20 INFO User logout
2026-09-15 09:12:00 WARNING Disk usage reached 80%
2026-09-15 09:13:10 INFO Backup started
2026-09-15 09:14:30 INFO Backup completed
2026-09-15 09:15:00 ERROR Backup verification failed
EOF
Create another log:

cat > logs/nginx.log <<'EOF'
10.0.1.10 GET / 200
10.0.1.11 GET /login 200
10.0.1.12 GET /api/users 200
10.0.1.13 GET /api/orders 500
10.0.1.14 GET /payment 200
10.0.1.15 GET /api/products 404
10.0.1.16 GET /login 200
10.0.1.17 GET /checkout 502
10.0.1.18 GET / 200
10.0.1.19 GET /api/users 500
EOF
Create files for find practice:

touch data/app.log
touch data/test.txt
touch data/config.txt
touch data/database.log
touch app/config.yaml
touch app/application.conf
touch backup/backup.log
🔹 Part 2 — head
Problem 1
Display the first 10 lines of:

logs/application.log
Solution
head logs/application.log
Problem 2
Display only the first 5 lines.

Solution
head -n 5 logs/application.log
You can also use:

head -5 logs/application.log
Problem 3
Display the first 3 lines of nginx.log.

head -n 3 logs/nginx.log
🔹 Part 3 — tail
Problem 4
Display the last 10 lines of application.log.

Solution
tail logs/application.log
Problem 5
Display the last 5 lines.

tail -n 5 logs/application.log
Problem 6
Display the last 3 lines of nginx.log.

tail -n 3 logs/nginx.log
🔹 Part 4 — tail -f
This is very important for DevOps interviews.

Problem 7
You are troubleshooting an application and want to continuously monitor its log.

Start monitoring:

logs/application.log
Solution
tail -f logs/application.log
Keep the command running.

Open another terminal and execute:

echo "2026-09-15 10:00:00 ERROR New application failure" >> ~/linux-search-lab/logs/application.log
You should see the new line appear automatically.

Exit
Ctrl + C
🔹 Part 5 — grep
This is one of the most important Linux commands for DevOps troubleshooting.

Think:

grep = Search inside file
Problem 8 — Search ERROR
Find all lines containing:

ERROR
in application.log.

Solution
grep "ERROR" logs/application.log
Problem 9 — Search INFO
Find all INFO entries.

grep "INFO" logs/application.log
Problem 10 — Search WARNING
Find all warning messages.

grep "WARNING" logs/application.log
🔹 Part 6 — Case-Insensitive Search
Problem 11
Suppose your logs contain:

ERROR
error
Error
ErRoR
Search for all variations.

Solution
grep -i "error" logs/application.log
Remember
grep       → case-sensitive
grep -i    → case-insensitive
🔹 Part 7 — Count Matching Lines
This is an important extension for interviews.

Problem 12
How many ERROR entries exist?

Solution
grep -c "ERROR" logs/application.log
Problem 13
How many INFO entries exist?

grep -c "INFO" logs/application.log
🔹 Part 8 — Show Line Numbers
Problem 14
Find all ERROR lines and display their line numbers.

Solution
grep -n "ERROR" logs/application.log
Example:

6:2026-09-15 09:05:10 ERROR Database connection failed
7:2026-09-15 09:05:15 ERROR Database timeout
This is extremely useful when troubleshooting large log files.

🔹 Part 9 — Combine grep Options
Problem 15
Search for error regardless of case and show line numbers.

Solution
grep -in "error" logs/application.log
Problem 16
Search for ERROR and show the number of matching lines.

grep -c "ERROR" logs/application.log
Problem 17
Search for ERROR and display line numbers.

grep -n "ERROR" logs/application.log
🔹 Part 10 — Recursive Search
Think:

grep     → search file
grep -r  → search directory + subdirectories
Problem 18
Search for ERROR inside the entire logs directory.

Solution
grep -r "ERROR" logs/
Problem 19
Search recursively for INFO.

grep -r "INFO" logs/
Problem 20
Search recursively for ERROR, ignoring case.

grep -ri "error" logs/
Problem 21
Search recursively and show line numbers.

grep -rn "ERROR" logs/
🔹 Part 11 — Search Multiple Files
Problem 22
Search for 500 across all files under logs.

Solution
grep -r "500" logs/
Problem 23
Search for failed across all log files, ignoring case.

grep -ri "failed" logs/
🔹 Part 12 — Search and Exclude
Problem 24
Search for ERROR, but exclude lines containing:

Backup
Solution
grep "ERROR" logs/application.log | grep -v "Backup"
grep -v means:

NOT / exclude
🔹 Part 13 — find
Now move from:

grep → Search CONTENT
to:

find → Search FILES/DIRECTORIES
This distinction is very important.

Problem 25 — Find by Name
Find:

test.txt
under your lab directory.

Solution
find ~/linux-search-lab -name "test.txt"
Problem 26
Find all .log files.

find ~/linux-search-lab -name "*.log"
Problem 27
Find all .txt files.

find ~/linux-search-lab -name "*.txt"
Problem 28
Find all .conf files.

find ~/linux-search-lab -name "*.conf"
🔹 Part 14 — Case-Insensitive find
Problem 29
Find files named TEST.TXT, test.txt, Test.txt, etc.

Solution
find ~/linux-search-lab -iname "test.txt"
Remember:

-name   → case-sensitive
-iname  → case-insensitive
🔹 Part 15 — Find by File Type
Problem 30
Find all regular files.

find ~/linux-search-lab -type f
Problem 31
Find all directories.

find ~/linux-search-lab -type d
Problem 32
Find all log files.

find ~/linux-search-lab -type f -name "*.log"
🔹 Part 16 — Find Large Files
Very important for disk troubleshooting.

Problem 33
Find files larger than 100 MB.

Solution
find ~/linux-search-lab -type f -size +100M
Problem 34
Find files larger than 500 MB across the server.

sudo find / -type f -size +500M 2>/dev/null
Problem 35
Find files larger than 1 GB.

sudo find / -type f -size +1G 2>/dev/null
🔹 Part 17 — Create Large Files for Practice
Your lab files aren't large enough to practice -size.

Create a 200 MB test file:

dd if=/dev/zero of=data/large-file.dat bs=1M count=200
Now find it:

find ~/linux-search-lab -type f -size +100M
Then delete it:

rm data/large-file.dat
🔹 Part 18 — Real DevOps Scenario
🚨 Scenario 1 — Application Error
Your application team says:

"The application is failing randomly."

You have:

logs/application.log
Your Tasks
Without looking at the solution:

Find all errors.
Display their line numbers.
Count the errors.
Find warnings.
Search for database-related problems.
Search for payment-related problems.
Solution
grep "ERROR" logs/application.log

grep -n "ERROR" logs/application.log

grep -c "ERROR" logs/application.log

grep "WARNING" logs/application.log

grep -i "database" logs/application.log

grep -i "payment" logs/application.log
🔹 Part 19 — Real DevOps Scenario
🚨 Scenario 2 — Find Large Files
Your EC2 server has:

Disk usage = 95%
Your manager asks:

"Find files larger than 500 MB."

Solution
sudo find / -type f -size +500M 2>/dev/null
Then find files larger than 1 GB:

sudo find / -type f -size +1G 2>/dev/null
🔹 Part 20 — Real DevOps Scenario
🚨 Scenario 3 — Monitor Production Logs
You have deployed a new version.

You want to watch the application log in real time.

Solution
tail -f logs/application.log
In another terminal:

echo "ERROR deployment failed" >> logs/application.log
Observe the error appearing in the first terminal.

🔹 Part 21 — Real DevOps Scenario
🚨 Scenario 4 — Find Configuration File
You know the application has a configuration file somewhere under:

~/linux-search-lab
but you don't know its exact location.

Find:

application.conf
Solution
find ~/linux-search-lab -name "application.conf"
🔹 Part 22 — Important Combined Commands
These combinations are extremely useful in real DevOps work.

Search errors with line numbers
grep -n "ERROR" application.log
Case-insensitive error search
grep -i "error" application.log
Count errors
grep -c "ERROR" application.log
Search recursively
grep -rn "ERROR" /var/log/
Find log files
find /var/log -type f -name "*.log"
Find large log files
find /var/log -type f -size +100M 2>/dev/null
Find large files anywhere
sudo find / -type f -size +500M 2>/dev/null
Monitor a log
tail -f application.log
🧠 The Most Important Concept
Don't mix up grep and find.

             What are you searching?
                      │
          ┌───────────┴───────────┐
          │                       │
      FILE NAME               FILE CONTENT
          │                       │
        find                    grep
          │                       │
   "Where is the file?"    "What is inside?"
Example
Find a file called application.log:

find / -name "application.log"
Find ERROR inside that file:

grep "ERROR" application.log
🎯 Your Practice Challenge — No Looking at Solutions
Now try these 10 problems without looking above.

Challenge 1
Display first 10 lines of application.log.

Challenge 2
Display last 5 lines.

Challenge 3
Find all ERROR messages.

Challenge 4
Find error ignoring case.

Challenge 5
Show error line numbers.

Challenge 6
Count the number of errors.

Challenge 7
Search recursively for ERROR under logs/.

Challenge 8
Find all .log files under your lab directory.

Challenge 9
Find all files larger than 100 MB.

Challenge 10
Continuously monitor application.log while another terminal adds new log entries.

⭐ Commands You Should Be Able to Use Without Thinking
head
tail
tail -f

grep
grep -i
grep -n
grep -c
grep -r
grep -ri
grep -rn

find
find -name
find -iname
find -type f
find -type d
find -size
Once you're comfortable with these, the next level should be grep + pipe (|) + awk + sed + sort + uniq + xargs, because that's where Linux log troubleshooting becomes much more powerful.

