# Process Management, Monitoring, Networking, Disk Management

- ps aux => see all the running processes (this method is more readable). does show you the memory utilization

- ps aux | nl or ps aux | wc -l   => checks the number of processes that are running.

- ps -ef => does the same thing as ps aux however this doe not show you the memory utilization

- kill PID => if you want to kill a specific process.

- ps aux | grep java => the grep keyword is used to filter, give me specific information only e.g java in this context.

- ps aux | grep java | grep -v grep

- kill -9 PID => forcefully killing the process

- kill -3

- kill -STOP 4048

- kill -CONT 4048

- renice -n 10 -p 4048 => a command to decrease the priority of a process.

- systemctl list-units --type=service  => this command shows the running services on the linux machine

- systemctl stop/ start cron.service => stops a specific service or starts it.

#     **** Monitoring phase ****

 - top => monitor processes, what process consumes the most CPU, memory.

 - htop => providing same info with a pretty UI interface.(better than top)

 - vmstat => reports system performance

- free -m => shows you the free memory that is currently available.

- free -h => human readable format

- nproc => shows you how many CPU the vm has

- df -h => to check the disc

- du -sh * => check the disc in terms of folder

- lsblk => lists the blocks that are attached to the instnace

- fdisk -l => gives you more information compared to lsblk

