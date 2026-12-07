# alx-system_engineering-devops

**My solutions for the ALX Software Engineering "System Engineering & DevOps" curriculum: shell scripting, networking, web servers, load balancing, configuration management, debugging and monitoring, one folder per project.**

## Project folders

| Folder | Topic |
|--------|-------|
| `0x00-shell_basics` | Basic navigation and file commands (`pwd`, `ls`, `cd`, `mv`, `ln`, magic files) |
| `0x01-shell_permissions` | Users, groups, `chmod`, `chown`, `su`, `sudo` |
| `0x02-shell_redirections` | Redirections, pipes, `head`/`tail`/`grep`/`find` one-liners |
| `0x03-shell_variables_expansions` | Aliases, environment variables, arithmetic and brace expansion, rot13 and base conversion |
| `0x04-loops_conditions_and_parsing` | Bash loops, conditions, `cut`, parsing `/etc/passwd` and Apache logs |
| `0x05-processes_and_signals` | PIDs, `ps`, `kill`, signals, a PID-file manager and a zombie process in C |
| `0x06-regular_expressions` | Ruby regex exercises (`.rb` files, phone numbers, repetition tokens) |
| `0x07-networking_basics` | OSI model, network types, MAC/IP, TCP/UDP, ports, host reachability |
| `0x08-networking_basics_2` | `/etc/hosts`, attached IPs, listening ports |
| `0x09-web_infrastructure_design` | Web infrastructure design write-ups: simple stack, distributed, secured and monitored, scaled up |
| `0x0A-configuration_management` | Puppet manifests: create a file, install a package, execute a command |
| `0x0B-ssh` | SSH key pairs, client configuration, a Puppet SSH config manifest |
| `0x0C-web_server` | Nginx install, domain name, redirection, custom 404 page, Puppet-based Nginx |
| `0x0D-web_stack_debugging_0` | Debugging: get a web server to return a page |
| `0x0E-web_stack_debugging_1` | Debugging: Nginx must listen on port 80 |
| `0x0F-load_balancer` | Custom HTTP response header, HAProxy load balancer setup |
| `0x10-https_ssl` | HTTPS/SSL: HAProxy SSL termination and HTTP to HTTPS redirect |
| `0x11-what_happens_when_your_type_google_com_in_your_browser_and_press_enter` | Blog post and diagram on the request lifecycle |
| `0x12-web_stack_debugging_2` | Debugging: run Nginx and the web stack as a non-root user |
| `0x13-firewall` | `ufw` rules and port forwarding |
| `0x14-mysql` | MySQL primary and replica configuration and backup script |
| `0x15-api` | Python scripts using a REST API: gather data, export to CSV and JSON |
| `0x16-api_advanced` | Reddit API: subscriber count, top ten, recursive listing, keyword count |
| `0x17-web_stack_debugging_3` | Debugging with `strace`, fixed with a Puppet manifest |
| `0x18-webstack_monitoring` | Datadog monitoring setup |
| `0x19-postmortem` | Incident postmortem and blog post |
| `0x1A-application_server` | Gunicorn service and config, Nginx config for an application server, no-downtime reload |
| `0x1B-web_stack_debugging_4` | Debugging with Puppet: resource-limit fixes |
| `attack_is_the_best_defense` | Security exercises: packet sniffing and a dictionary attack |
| `command_line_for_the_win` | Command-line game solutions and notes |
| `old-ssh`, `old-web_server` | Earlier copies of the SSH and web server projects |
| `img/` | Images used by the project write-ups |

## How to run

Bash tasks are standalone scripts with a shebang. Make them executable and run them on an Ubuntu host (several change system state, so use a disposable VM or container):

```bash
cd 0x04-loops_conditions_and_parsing
chmod +x 10-fizzbuzz
./10-fizzbuzz
```

Other tool-specific tasks:

```bash
# Puppet manifests (0x0A, 0x0B, 0x0C, 0x17, 0x1B)
puppet apply 0-create_a_file.pp

# Ruby regex (0x06)
ruby 0-simply_match_school.rb <text>

# Python API scripts (0x15, 0x16)
python3 0-gather_data_from_an_API.py <employee_id>
```

Server-side tasks (Nginx, HAProxy, MySQL, Gunicorn, Datadog) expect you to supply your own hosts and credentials; none are included in this repository.

## Author

- Bereket Zelalem
