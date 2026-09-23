<html>
<body>
<!--StartFragment--><html><head></head><body><p>Yes. I’ll convert the uploaded Linux lab into a <strong>clean, neat, fully copyable table format</strong>, while keeping the original content and commands.</p><h1>🐧 Linux File Viewing &amp; Searching — Hands-On Lab</h1><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate → DevOps Troubleshooting</p><hr><h2>1. Linux Commands Quick Reference</h2>
Command | Purpose | Example
-- | -- | --
head | View beginning of file | head application.log
head -n 5 | View first 5 lines | head -n 5 application.log
tail | View end of file | tail application.log
tail -n 5 | View last 5 lines | tail -n 5 application.log
tail -f | Monitor file in real time | tail -f application.log
grep | Search file content | grep "ERROR" application.log
grep -i | Case-insensitive search | grep -i "error" application.log
grep -n | Show matching line numbers | grep -n "ERROR" application.log
grep -c | Count matching lines | grep -c "ERROR" application.log
grep -r | Recursive content search | grep -r "ERROR" logs/
grep -ri | Recursive + case-insensitive | grep -ri "error" logs/
grep -rn | Recursive + line numbers | grep -rn "ERROR" logs/
grep -v | Exclude matching lines | grep -v "Backup" application.log
find -name | Find file by name | find . -name "*.log"
find -iname | Case-insensitive filename search | find . -iname "test.txt"
find -type f | Find regular files | find . -type f
find -type d | Find directories | find . -type d
find -size | Find files by size | find . -type f -size +100M

<hr><h1>⭐ Commands to Memorize</h1><pre><code class="language-text">head
tail
tail -f

grep
grep -i
grep -n
grep -c
grep -r
grep -ri
grep -rn
grep -v

find
find -name
find -iname
find -type f
find -type d
find -size</code></pre><p><strong>Next level from this lab:</strong></p><pre><code class="language-text">grep
  ↓
pipe (|)
  ↓
awk
  ↓
sed
  ↓
sort
  ↓
uniq
  ↓
xargs</code></pre><p>This is where Linux log troubleshooting becomes much more powerful.</p></body></html><!--EndFragment-->
</body>
</html>