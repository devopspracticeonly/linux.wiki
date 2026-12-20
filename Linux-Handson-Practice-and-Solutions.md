</p><h1>🐧 Linux Hands-on Practice — Solutions</h1><blockquote><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate → Advanced → Troubleshooting<br><strong>Goal:</strong> DevOps / AWS / Linux interview preparation</p></blockquote><hr><h1>🔹 1. Basic Linux Commands</h1><h3>1. Check the current user</h3><pre><code class="language-bash">whoami
</code></pre><h3>2. Check the hostname</h3><pre><code class="language-bash">hostname
</code></pre><h3>3. Display the current date and time</h3><pre><code class="language-bash">date
</code></pre><h3>4. Display the current working directory</h3><pre><code class="language-bash">pwd
</code></pre><h3>5. List files</h3><pre><code class="language-bash">ls
</code></pre><p>Detailed listing:</p><pre><code class="language-bash">ls -l
</code></pre><p>Include hidden files:</p><pre><code class="language-bash">ls -la
</code></pre><h3>6. Create a directory</h3><pre><code class="language-bash">mkdir devops
</code></pre><h3>7. Create nested directories</h3><pre><code class="language-bash">mkdir -p devops/linux/practice
</code></pre><h3>8. Change directory</h3><pre><code class="language-bash">cd devops
</code></pre><h3>9. Go back one directory</h3><pre><code class="language-bash">cd ..
</code></pre><h3>10. Go to home directory</h3><pre><code class="language-bash">cd ~
</code></pre><hr><h1>🔹 2. File Management</h1><h3>1. Create an empty file</h3><pre><code class="language-bash">touch test.txt
</code></pre><h3>2. Create multiple files</h3><pre><code class="language-bash">touch file1.txt file2.txt file3.txt
</code></pre><h3>3. Display file contents</h3><pre><code class="language-bash">cat test.txt
</code></pre><h3>4. Create a file with content</h3><pre><code class="language-bash">echo "Hello Linux" &gt; test.txt
</code></pre><h3>5. Append content</h3><pre><code class="language-bash">echo "Welcome to DevOps" &gt;&gt; test.txt
</code></pre><h3>6. Copy a file</h3><pre><code class="language-bash">cp test.txt backup.txt
</code></pre><h3>7. Copy a directory</h3><pre><code class="language-bash">cp -r devops devops-backup
</code></pre><h3>8. Rename a file</h3><pre><code class="language-bash">mv test.txt linux.txt
</code></pre><h3>9. Move a file</h3><pre><code class="language-bash">mv linux.txt /tmp/
</code></pre><h3>10. Delete a file</h3><pre><code class="language-bash">rm /tmp/linux.txt
</code></pre><h3>11. Delete a directory</h3><pre><code class="language-bash">rm -r devops
</code></pre><h3>12. Force delete</h3><pre><code class="language-bash">rm -rf devops
</code></pre><p>⚠️ Be extremely careful with <code inline="">rm -rf</code>.</p><hr><h1>🔹 3. File Viewing &amp; Searching</h1><h3>1. View the first 10 lines</h3><pre><code class="language-bash">head file.txt
</code></pre><h3>2. View the last 10 lines</h3><pre><code class="language-bash">tail file.txt
</code></pre><h3>3. View the last 50 lines</h3><pre><code class="language-bash">tail -50 file.txt
</code></pre><h3>4. Continuously monitor a log file</h3><pre><code class="language-bash">tail -f /var/log/messages
</code></pre><p>On systems using systemd:</p><pre><code class="language-bash">journalctl -f
</code></pre><h3>5. Search for a word</h3><pre><code class="language-bash">grep "error" application.log
</code></pre><h3>6. Case-insensitive search</h3><pre><code class="language-bash">grep -i "error" application.log
</code></pre><h3>7. Search recursively</h3><pre><code class="language-bash">grep -r "error" /var/log/
</code></pre><h3>8. Display matching line numbers</h3><pre><code class="language-bash">grep -n "error" application.log
</code></pre><h3>9. Find a file by name</h3><pre><code class="language-bash">find / -name "test.txt" 2&gt;/dev/null
</code></pre><h3>10. Find files larger than 100 MB</h3><pre><code class="language-bash">find / -type f -size +100M 2&gt;/dev/null
</code></pre><hr><h1>🔹 4. File Permissions</h1><h3>1. Check permissions</h3><pre><code class="language-bash">ls -l test.txt
</code></pre><p>Example:</p><pre><code class="language-text">-rw-r--r-- 1 ec2-user ec2-user 100 test.txt
</code></pre><h3>2. Give execute permission</h3><pre><code class="language-bash">chmod +x script.sh
</code></pre><h3>3. Set permissions to <code inline="">755</code></h3><pre><code class="language-bash">chmod 755 script.sh
</code></pre><h3>4. Set permissions to <code inline="">644</code></h3><pre><code class="language-bash">chmod 644 test.txt
</code></pre><h3>5. Set private permissions</h3><pre><code class="language-bash">chmod 600 secret.txt
</code></pre><h3>6. Change file owner</h3><pre><code class="language-bash">sudo chown user1 test.txt
</code></pre><h3>7. Change owner and group</h3><pre><code class="language-bash">sudo chown user1:developers test.txt
</code></pre><h3>8. Change directory ownership recursively</h3><pre><code class="language-bash">sudo chown -R user1:developers /opt/application
</code></pre><hr><h1>🔹 5. Users &amp; Groups</h1><h3>1. Create a user</h3><pre><code class="language-bash">sudo useradd devops
</code></pre><h3>2. Create a user with home directory</h3><pre><code class="language-bash">sudo useradd -m devops
</code></pre><h3>3. Set password</h3><pre><code class="language-bash">sudo passwd devops
</code></pre><h3>4. Check user information</h3><pre><code class="language-bash">id devops
</code></pre><h3>5. Create a group</h3><pre><code class="language-bash">sudo groupadd developers
</code></pre><h3>6. Add user to group</h3><pre><code class="language-bash">sudo usermod -aG developers devops
</code></pre><h3>7. Check user's groups</h3><pre><code class="language-bash">groups devops
</code></pre><h3>8. Switch user</h3><pre><code class="language-bash">su - devops
</code></pre><h3>9. Delete user</h3><pre><code class="language-bash">sudo userdel devops
</code></pre><h3>10. Delete user and home directory</h3><pre><code class="language-bash">sudo userdel -r devops
</code></pre><hr><h1>🔹 6. Process Management</h1><h3>1. Display running processes</h3><pre><code class="language-bash">ps
</code></pre><h3>2. Display all processes</h3><pre><code class="language-bash">ps aux
</code></pre><h3>3. Search for a process</h3><pre><code class="language-bash">ps aux | grep nginx
</code></pre><h3>4. Monitor processes interactively</h3><pre><code class="language-bash">top
</code></pre><p>If installed:</p><pre><code class="language-bash">htop
</code></pre><h3>5. Find process ID</h3><pre><code class="language-bash">pgrep nginx
</code></pre><h3>6. Kill a process</h3><pre><code class="language-bash">kill &lt;PID&gt;
</code></pre><h3>7. Force kill a process</h3><pre><code class="language-bash">kill -9 &lt;PID&gt;
</code></pre><h3>8. Display process tree</h3><pre><code class="language-bash">pstree
</code></pre><h3>9. Check processes started by a user</h3><pre><code class="language-bash">ps -u ec2-user
</code></pre><hr><h1>🔹 7. CPU &amp; Memory Troubleshooting</h1><h3>1. Check CPU information</h3><pre><code class="language-bash">lscpu
</code></pre><h3>2. Check memory</h3><pre><code class="language-bash">free -h
</code></pre><h3>3. Check CPU load</h3><pre><code class="language-bash">uptime
</code></pre><h3>4. Monitor CPU and memory</h3><pre><code class="language-bash">top
</code></pre><h3>5. Identify high CPU processes</h3><pre><code class="language-bash">ps aux --sort=-%cpu | head
</code></pre><h3>6. Identify high memory processes</h3><pre><code class="language-bash">ps aux --sort=-%mem | head
</code></pre><h3>7. Check load average</h3><pre><code class="language-bash">uptime
</code></pre><p>Example:</p><pre><code class="language-text">load average: 0.50, 0.60, 0.40
</code></pre><hr><h1>🔹 8. Disk Management</h1><h3>1. Check disk usage</h3><pre><code class="language-bash">df -h
</code></pre><h3>2. Check inode usage</h3><pre><code class="language-bash">df -i
</code></pre><h3>3. Check directory size</h3><pre><code class="language-bash">du -sh /var/log
</code></pre><h3>4. Check sizes of directories</h3><pre><code class="language-bash">du -sh /var/* 2&gt;/dev/null
</code></pre><h3>5. Find large files</h3><pre><code class="language-bash">find / -type f -size +500M 2&gt;/dev/null
</code></pre><h3>6. Check mounted filesystems</h3><pre><code class="language-bash">mount
</code></pre><p>or:</p><pre><code class="language-bash">findmnt
</code></pre><h3>7. List block devices</h3><pre><code class="language-bash">lsblk
</code></pre><h3>8. Check disks</h3><pre><code class="language-bash">sudo fdisk -l
</code></pre><hr><h1>🔹 9. Networking</h1><h3>1. Display IP address</h3><pre><code class="language-bash">ip addr
</code></pre><p>Short version:</p><pre><code class="language-bash">ip a
</code></pre><h3>2. Display routing table</h3><pre><code class="language-bash">ip route
</code></pre><h3>3. Test connectivity</h3><pre><code class="language-bash">ping google.com
</code></pre><h3>4. Test DNS</h3><pre><code class="language-bash">nslookup google.com
</code></pre><p>or:</p><pre><code class="language-bash">dig google.com
</code></pre><h3>5. Check connectivity to a specific port</h3><pre><code class="language-bash">nc -zv &lt;server-ip&gt; 80
</code></pre><p>Example:</p><pre><code class="language-bash">nc -zv 10.0.1.10 22
</code></pre><h3>6. Check listening ports</h3><pre><code class="language-bash">ss -lnt
</code></pre><p>More detailed:</p><pre><code class="language-bash">ss -lntp
</code></pre><h3>7. Display established connections</h3><pre><code class="language-bash">ss -ant
</code></pre><h3>8. Test HTTP connectivity</h3><pre><code class="language-bash">curl http://example.com
</code></pre><h3>9. Display HTTP headers</h3><pre><code class="language-bash">curl -I http://example.com
</code></pre><h3>10. Check public IP</h3><pre><code class="language-bash">curl ifconfig.me
</code></pre><hr><h1>🔹 10. SSH Practice</h1><h3>1. SSH into a server</h3><pre><code class="language-bash">ssh -i my-key.pem ec2-user@&lt;PUBLIC-IP&gt;
</code></pre><h3>2. Specify a different SSH port</h3><pre><code class="language-bash">ssh -p 2222 user@server-ip
</code></pre><h3>3. Copy file to remote server</h3><pre><code class="language-bash">scp file.txt ec2-user@&lt;SERVER-IP&gt;:/tmp/
</code></pre><p>Using a key:</p><pre><code class="language-bash">scp -i my-key.pem file.txt ec2-user@&lt;SERVER-IP&gt;:/tmp/
</code></pre><h3>4. Copy directory</h3><pre><code class="language-bash">scp -r application/ ec2-user@&lt;SERVER-IP&gt;:/opt/
</code></pre><h3>5. Fix PEM permissions</h3><pre><code class="language-bash">chmod 400 my-key.pem
</code></pre><h3>6. Test SSH with verbose output</h3><pre><code class="language-bash">ssh -vvv -i my-key.pem ec2-user@&lt;SERVER-IP&gt;
</code></pre><hr><h1>🔹 11. Package Management</h1><h2>Amazon Linux / RHEL</h2><h3>1. Update packages</h3><pre><code class="language-bash">sudo dnf update -y
</code></pre><p>For older Amazon Linux:</p><pre><code class="language-bash">sudo yum update -y
</code></pre><h3>2. Install Nginx</h3><pre><code class="language-bash">sudo dnf install nginx -y
</code></pre><h3>3. Remove package</h3><pre><code class="language-bash">sudo dnf remove nginx -y
</code></pre><h3>4. Search package</h3><pre><code class="language-bash">dnf search nginx
</code></pre><h3>5. Check installed package</h3><pre><code class="language-bash">rpm -qa | grep nginx
</code></pre><hr><h1>🔹 12. Service Management</h1><h3>1. Check Nginx status</h3><pre><code class="language-bash">sudo systemctl status nginx
</code></pre><h3>2. Start Nginx</h3><pre><code class="language-bash">sudo systemctl start nginx
</code></pre><h3>3. Stop Nginx</h3><pre><code class="language-bash">sudo systemctl stop nginx
</code></pre><h3>4. Restart Nginx</h3><pre><code class="language-bash">sudo systemctl restart nginx
</code></pre><h3>5. Reload Nginx</h3><pre><code class="language-bash">sudo systemctl reload nginx
</code></pre><h3>6. Enable Nginx at boot</h3><pre><code class="language-bash">sudo systemctl enable nginx
</code></pre><h3>7. Check whether service is enabled</h3><pre><code class="language-bash">systemctl is-enabled nginx
</code></pre><h3>8. Check service logs</h3><pre><code class="language-bash">journalctl -u nginx
</code></pre><hr><h1>🔹 13. Environment Variables</h1><h3>1. Display environment variables</h3><pre><code class="language-bash">env
</code></pre><h3>2. Display a specific variable</h3><pre><code class="language-bash">echo $PATH
</code></pre><h3>3. Create a temporary variable</h3><pre><code class="language-bash">export APP_ENV=prod
</code></pre><p>Verify:</p><pre><code class="language-bash">echo $APP_ENV
</code></pre><h3>4. Make variable persistent</h3><p>Edit:</p><pre><code class="language-bash">vi ~/.bashrc
</code></pre><p>Add:</p><pre><code class="language-bash">export APP_ENV=prod
</code></pre><p>Then:</p><pre><code class="language-bash">source ~/.bashrc
</code></pre><p>Verify:</p><pre><code class="language-bash">echo $APP_ENV
</code></pre><hr><h1>🔹 14. Linux Logs</h1><h3>1. View system logs</h3><pre><code class="language-bash">journalctl
</code></pre><h3>2. View recent logs</h3><pre><code class="language-bash">journalctl -n 50
</code></pre><h3>3. Follow logs</h3><pre><code class="language-bash">journalctl -f
</code></pre><h3>4. View logs for a service</h3><pre><code class="language-bash">journalctl -u nginx
</code></pre><h3>5. View today's logs</h3><pre><code class="language-bash">journalctl --since today
</code></pre><h3>6. Search logs for errors</h3><pre><code class="language-bash">journalctl | grep -i error
</code></pre><h3>7. Check authentication logs</h3><p>On many RHEL/Amazon Linux systems:</p><pre><code class="language-bash">sudo tail -f /var/log/secure
</code></pre><hr><h1>🔹 15. Cron Jobs</h1><h3>1. View current user's cron jobs</h3><pre><code class="language-bash">crontab -l
</code></pre><h3>2. Edit cron jobs</h3><pre><code class="language-bash">crontab -e
</code></pre><h3>3. Create a job that runs every 5 minutes</h3><pre><code class="language-cron">*/5 * * * * /home/ec2-user/script.sh
</code></pre><h3>4. Run a script every day at 2 AM</h3><pre><code class="language-cron">0 2 * * * /home/ec2-user/backup.sh
</code></pre><h3>5. Remove cron jobs</h3><pre><code class="language-bash">crontab -r
</code></pre><hr><h1>🔹 16. Shell Scripting</h1><h3>1. Create a script</h3><pre><code class="language-bash">vi script.sh
</code></pre><p>Add:</p><pre><code class="language-bash">#!/bin/bash

echo "Hello DevOps"
</code></pre><h3>2. Give execute permission</h3><pre><code class="language-bash">chmod +x script.sh
</code></pre><h3>3. Execute script</h3><pre><code class="language-bash">./script.sh
</code></pre><h3>4. Create variables</h3><pre><code class="language-bash">#!/bin/bash

NAME="Rohit"

echo "Hello $NAME"
</code></pre><h3>5. Use conditions</h3><pre><code class="language-bash">#!/bin/bash

if [ -f /etc/passwd ]; then
    echo "File exists"
else
    echo "File does not exist"
fi
</code></pre><h3>6. Use loops</h3><pre><code class="language-bash">#!/bin/bash

for server in server1 server2 server3
do
    echo "Checking $server"
done
</code></pre><hr><h1>🔹 17. Sudo &amp; Root Troubleshooting</h1><h3>1. Check current user</h3><pre><code class="language-bash">whoami
</code></pre><h3>2. Check sudo access</h3><pre><code class="language-bash">sudo -l
</code></pre><h3>3. Switch to root</h3><pre><code class="language-bash">sudo -i
</code></pre><h3>4. Execute command as root</h3><pre><code class="language-bash">sudo &lt;command&gt;
</code></pre><h3>5. Check sudo configuration</h3><pre><code class="language-bash">sudo visudo
</code></pre><p>⚠️ Don't directly edit <code inline="">/etc/sudoers</code> with a normal editor. Use <code inline="">visudo</code>.</p><hr><h1>🔹 18. Linux Troubleshooting Scenarios</h1><h2>Scenario 1 — Disk is 100% full</h2><h3>Issue</h3><p>A server is reporting:</p><pre><code class="language-text">No space left on device
</code></pre><h3>Troubleshooting</h3><pre><code class="language-bash">df -h
</code></pre><p>Check directories:</p><pre><code class="language-bash">sudo du -sh /var/* 2&gt;/dev/null
</code></pre><p>Find large files:</p><pre><code class="language-bash">sudo find / -type f -size +1G 2&gt;/dev/null
</code></pre><p>Check inodes:</p><pre><code class="language-bash">df -i
</code></pre><h3>Questions</h3><ol><li><p>What is consuming disk space?</p></li><li><p>Is the issue disk capacity or inode exhaustion?</p></li><li><p>Which logs are consuming the most space?</p></li><li><p>How would you safely clean up the disk?</p></li></ol><hr><h1>🔹 Scenario 2 — High CPU Usage</h1><p>Check:</p><pre><code class="language-bash">top
</code></pre><p>Then:</p><pre><code class="language-bash">ps aux --sort=-%cpu | head
</code></pre><p>Find the process:</p><pre><code class="language-bash">ps -ef | grep &lt;process&gt;
</code></pre><p>Check CPU information:</p><pre><code class="language-bash">lscpu
</code></pre><h3>Questions</h3><ol><li><p>Which process is consuming CPU?</p></li><li><p>How would you identify the PID?</p></li><li><p>How would you stop the process?</p></li><li><p>When would you use <code inline="">kill -9</code>?</p></li></ol><hr><h1>🔹 Scenario 3 — High Memory Usage</h1><p>Check:</p><pre><code class="language-bash">free -h
</code></pre><p>Then:</p><pre><code class="language-bash">top
</code></pre><p>Find high-memory processes:</p><pre><code class="language-bash">ps aux --sort=-%mem | head
</code></pre><h3>Questions</h3><ol><li><p>Which process is consuming memory?</p></li><li><p>Is swap being used?</p></li><li><p>How would you investigate memory leaks?</p></li><li><p>What happens if available memory reaches zero?</p></li></ol><hr><h1>🔹 Scenario 4 — Nginx is not accessible</h1><p>Check:</p><pre><code class="language-bash">sudo systemctl status nginx
</code></pre><p>Check whether it is listening:</p><pre><code class="language-bash">sudo ss -lntp | grep :80
</code></pre><p>Test locally:</p><pre><code class="language-bash">curl http://localhost
</code></pre><p>Check logs:</p><pre><code class="language-bash">sudo journalctl -u nginx
</code></pre><p>Also:</p><pre><code class="language-bash">sudo tail -f /var/log/nginx/error.log
</code></pre><h3>Questions</h3><ol><li><p>Is Nginx running?</p></li><li><p>Is port 80 listening?</p></li><li><p>Is the application responding locally?</p></li><li><p>Is the firewall/security group allowing port 80?</p></li><li><p>What do the Nginx logs show?</p></li></ol><hr><h1>🔹 Scenario 5 — SSH is not working</h1><p>Check from client:</p><pre><code class="language-bash">ssh -vvv -i my-key.pem ec2-user@&lt;IP&gt;
</code></pre><p>On the server:</p><pre><code class="language-bash">sudo systemctl status sshd
</code></pre><p>Check port:</p><pre><code class="language-bash">sudo ss -lntp | grep :22
</code></pre><p>Check SSH logs:</p><pre><code class="language-bash">sudo journalctl -u sshd
</code></pre><p>Check permissions:</p><pre><code class="language-bash">ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
</code></pre><h3>Questions</h3><ol><li><p>Is <code inline="">sshd</code> running?</p></li><li><p>Is port 22 listening?</p></li><li><p>Is the security group allowing port 22?</p></li><li><p>Is the username correct?</p></li><li><p>Are SSH key permissions correct?</p></li></ol><hr><h1>🔹 Scenario 6 — Server cannot resolve DNS</h1><p>Test:</p><pre><code class="language-bash">ping 8.8.8.8
</code></pre><p>Then:</p><pre><code class="language-bash">ping google.com
</code></pre><p>If IP connectivity works but DNS fails:</p><pre><code class="language-bash">nslookup google.com
</code></pre><p>or:</p><pre><code class="language-bash">dig google.com
</code></pre><p>Check:</p><pre><code class="language-bash">cat /etc/resolv.conf
</code></pre><h3>Question</h3><p><strong>If you can ping <code inline="">8.8.8.8</code> but cannot ping <code inline="">google.com</code>, what is the likely problem?</strong></p><p><strong>Answer:</strong> DNS resolution.</p><hr><h1>🔹 Scenario 7 — Process is running but application is inaccessible</h1><p>Check process:</p><pre><code class="language-bash">ps aux | grep &lt;application&gt;
</code></pre><p>Check listening ports:</p><pre><code class="language-bash">ss -lntp
</code></pre><p>Check application logs:</p><pre><code class="language-bash">journalctl -u &lt;service&gt;
</code></pre><p>Test locally:</p><pre><code class="language-bash">curl localhost:&lt;PORT&gt;
</code></pre><p>Then check:</p><ul><li><p>Security Group</p></li><li><p>Network ACL</p></li><li><p>Firewall</p></li><li><p>Application binding address</p></li><li><p>Port configuration</p></li></ul><hr><h1>🔹 Scenario 8 — Permission denied</h1><p>Example:</p><pre><code class="language-bash">./script.sh
</code></pre><p>Output:</p><pre><code class="language-text">Permission denied
</code></pre><p>Check:</p><pre><code class="language-bash">ls -l script.sh
</code></pre><p>Fix:</p><pre><code class="language-bash">chmod +x script.sh
</code></pre><p>If ownership is incorrect:</p><pre><code class="language-bash">sudo chown ec2-user:ec2-user script.sh
</code></pre><hr><h1>🔹 Scenario 9 — Find which process is using a port</h1><p>For port <code inline="">8080</code>:</p><pre><code class="language-bash">sudo ss -lntp | grep :8080
</code></pre><p>Alternative:</p><pre><code class="language-bash">sudo lsof -i :8080
</code></pre><p>Then identify the PID and process.</p><hr><h1>🔹 Scenario 10 — Log file is continuously growing</h1><p>Check:</p><pre><code class="language-bash">sudo du -sh /var/log/*
</code></pre><p>Find large files:</p><pre><code class="language-bash">sudo find /var/log -type f -size +500M -exec ls -lh {} \;
</code></pre><p>Monitor:</p><pre><code class="language-bash">sudo tail -f /var/log/application.log
</code></pre><p>Investigate the application generating the logs before deleting or truncating files.</p><hr><h1>🔹 19. Quick Interview Revision</h1><h2>Basic Commands</h2>
# | Requirement | Command
-- | -- | --
1 | Current user | whoami
2 | Current directory | pwd
3 | List files | ls -la
4 | Create directory | mkdir
5 | Create file | touch
6 | Copy file | cp
7 | Move/rename | mv
8 | Delete file | rm
9 | Search file | find
10 | Search content | grep

<hr><h1>🔹 20. DevOps Must-Know Linux Commands</h1><p>These are the commands I recommend memorizing for <strong>AWS/DevOps interviews</strong>:</p><pre><code class="language-bash">whoami
pwd
ls -la
cd
mkdir
touch
cp
mv
rm
cat
less
head
tail
grep
find
awk
sed
chmod
chown
ps
top
kill
free -h
df -h
du -sh
lsblk
ip a
ip route
ss -lntp
curl
ping
nslookup
systemctl
journalctl
ssh
scp
tar
gzip
crontab
sudo
</code></pre><hr><h1>🚀 Recommended Linux Learning Path</h1><h3><strong>Lab 1 — Linux Basics</strong></h3><p>Commands → Files → Directories → <code inline="">grep</code> → <code inline="">find</code></p><h3><strong>Lab 2 — Linux Administration</strong></h3><p>Users → Groups → Permissions → <code inline="">sudo</code> → Processes</p><h3><strong>Lab 3 — Linux Networking</strong></h3><p>IP → Routes → DNS → Ports → SSH → <code inline="">curl</code></p><h3><strong>Lab 4 — Linux Services</strong></h3><p>Packages → Nginx → <code inline="">systemctl</code> → <code inline="">journalctl</code></p><h3><strong>Lab 5 — Linux Storage</strong></h3><p><code inline="">df</code> → <code inline="">du</code> → Inodes → <code inline="">lsblk</code> → Mounts</p><h3><strong>Lab 6 — Shell Scripting</strong></h3><p>Variables → Conditions → Loops → Functions → Automation</p><h3><strong>Lab 7 — Linux Troubleshooting</strong></h3><p>High CPU → High memory → Disk full → SSH failure → DNS failure → Service failure → Port issues</p><p>This structure mirrors the practical progression of your Kubernetes material—from <strong>basic commands → administration → troubleshooting → interview revision</strong>.</p></body></html><!--EndFragment-->
</body>
</html>