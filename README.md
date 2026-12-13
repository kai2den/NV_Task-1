# NV ProjectLab Cybersecurity - Task 1

This repository contains my terminal work for Task 1 (Linux & Networking Fundamentals), completed on CachyOS. Each section below walks through the commands I ran and includes the matching screenshot.

## 1. File Permissions

I created `secret.txt` and `script.sh` in the project directory, then checked the default `umask` (`0022`) and initial permissions. I restricted `secret.txt` to `640` (`rw-r-----`) and made `script.sh` executable only for my user with `chmod u+x,go-rwx script.sh`. After that, I tested changing ownership of `secret.txt` to `root:root` with `chown` and switched it back to my account.

[screenshots/file_permissions.png]

## 2. User Management

To practice account administration, I created a group called `nv_interns` and added a test user named `nv_test` with a Bash shell and home directory. After setting a password, I checked the user and group IDs with `id nv_test`, switched into the account using `su - nv_test` to confirm `whoami`, and exited back to my main session.

[screenshots/user_management.png]

## 3. Networking Commands

In the first network check, I used `ip a` to inspect the active interfaces (`lo`, `wlan0` on `192.168.100.125/24`, and local Docker bridges) and `ip r` to view the default gateway (`192.168.100.1`). I then ran `ping -c 4 8.8.8.8`, which returned 4 packets with 0% packet loss.

[screenshots/network_commands_1.png]

In the second part, I listed open TCP and UDP sockets with `ss -tulnp`, resolved `example.com` using `getent hosts`, and checked the HTTPS response headers for `https://example.com` with `curl -I` (returning `HTTP/2 200`). Finally, I traced the first few network hops toward `1.1.1.1` with `tracepath`.

[screenshots/network_commands_2.png]
