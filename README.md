# Wazuh Home Lab

I built a small security monitoring lab with Wazuh. I set it up in Docker on my Ubuntu laptop, connected an agent, then did a few harmless things on purpose to see if Wazuh would catch them. It did. This page shows what I built, what the alerts looked like, and the problems I ran into along the way.

## What I wanted to do

I wanted hands-on practice with the kind of work a SOC analyst does: set up monitoring, make something suspicious happen, find the alert, and explain what it means.

## What I used

| Thing | Details |
|---|---|
| Computer | My Ubuntu laptop |
| Wazuh version | 4.9.2, single-node Docker setup |
| Containers | wazuh.manager, wazuh.indexer, wazuh.dashboard |
| Monitored machine | The same laptop, with the Wazuh agent installed (agent 001, named `laptop`) |
| Other tools | Docker, Docker Compose, Git |

## How it fits together

```
 +------------------------- My Ubuntu laptop -------------------------+
 |                                                                    |
 |  Wazuh agent  ------ sends logs and file changes ------>  Docker   |
 |  (installed on                                           +-------+ |
 |   the laptop)                                            |manager| |
 |                                                          |indexer| |
 |  It watches:                                             |dashbrd| |
 |   - login and sudo logs                                  +-------+ |
 |   - new user accounts                                        |     |
 |   - file changes in a test folder                   https://localhost
 +--------------------------------------------------------------------+
```

The agent is like a guard on the laptop. It sends what it sees to the manager. The manager checks it against rules and raises alerts. The indexer stores the alerts, and the dashboard is where I looked at them.

## How I set it up

1. Installed Docker and Git.
2. Set `vm.max_map_count=262144` so the indexer would run.
3. Downloaded the `wazuh-docker` project (version 4.9.2).
4. Generated the certificates the Wazuh pieces use to talk to each other:
   `docker compose -f generate-indexer-certs.yml run --rm generator`
5. Started everything with `docker compose up -d` and logged in at `https://localhost`.
6. Installed the agent using the command the dashboard generates under **Deploy new agent**.
7. Added a test folder for real-time file monitoring (more on that below).

I left the default login out of this page on purpose. The lab only ran on my own machine and was not open to the internet.

## Proof the agent was connected

![Agent active](screenshots/02-agent-active.png)

## What I tested and what Wazuh found

### Test A: Wrong passwords

I typed the wrong password at a `sudo` prompt a few times.

| Rule | Level | What it says | MITRE ATT&CK |
|---|---|---|---|
| 5557 | 5 | unix_chkpwd: Password check failed | T1110.001 Password Guessing |
| 5503 | 5 | PAM: User login failed | I didn't check this one |

Lots of failed passwords in a row can mean someone is guessing. Wazuh tagged it that way.

![Test A events](screenshots/05-test-a-failed-logins-events.png)
![Test A rule 5557 details](screenshots/06-test-a-rule-5557-expanded.png)

### Test B: New user account

I created a new user with `adduser`, then deleted it.

| Rule | Level | What it says | MITRE ATT&CK |
|---|---|---|---|
| 5902 | 8 | New user added to the system | T1136 Create Account |

Attackers sometimes make a new account so they can get back in later. That's why this one has a higher level than the failed passwords. The alert showed the account name, user ID, home folder, and shell.

![Test B events](screenshots/07-test-b-new-user-events.png)
![Test B rule 5902 details](screenshots/08-test-b-rule-5902-expanded.png)

### Test C: File changes

I told Wazuh to watch a test folder in real time. Then I made a file in it and changed the file.

| Rule | Level | What it says | MITRE ATT&CK |
|---|---|---|---|
| 554 | 5 | File added to the system | None on this rule |
| 550 | 7 | Integrity checksum changed | T1565.001 Stored Data Manipulation |

The second alert showed the file going from 12 bytes to 20 bytes, and the hashes (MD5, SHA-1, SHA-256) were different before and after. That's how you can prove a file was changed.

![Test C events](screenshots/09-test-c-fim-events.png)
![Test C rule 554 details](screenshots/10-test-c-rule-554-file-added.png)
![Test C rule 550 details](screenshots/11-test-c-rule-550-checksum-changed.png)

### A lot of noise

Even with nothing going on, my laptop made thousands of alerts. In one hour the agent sent 5,199 events, and most were rule 52002 (AppArmor DENIED, level 3). That's just Ubuntu blocking small things in the background. It's not an attack. The overview later showed about 3,400 low and 80 medium alerts for the day.

This showed me how much of security work is sorting real problems from normal noise. I used the search `NOT rule.id: 52002` to hide it while I looked for my tests.

![AppArmor noise](screenshots/04-apparmor-noise.png)
![Overview](screenshots/03-overview-alert-summary.png)

## Problems I ran into

| Problem | Why it happened | How I fixed it |
|---|---|---|
| Containers wouldn't start, and the certificate folder had folders instead of files | I started Wazuh before making the certificates, so Docker made empty folders with the certificate names | Deleted those folders with `sudo`, made the real certificates, then started again |
| "Permission denied" on Docker | My user wasn't in the docker group in that terminal | Ran `newgrp docker`. Logging out and back in fixes it for good |
| Dashboard said "No API available" (errors 3002 and 3099) | Some Wazuh programs inside the manager didn't start back up after a restart (modulesd, execd, syscheckd, logcollector) | Checked with `wazuh-control status`, then ran `wazuh-control restart` inside the manager container |
| Agent download gave a 403 error | I ran a template command that still had placeholders like `4.x.x` | Copied the real command from the dashboard instead |
| No file change alerts | By default Wazuh only scans every 12 hours, and I deleted my test file in seconds | Turned on real-time monitoring for a test folder and kept the file around |
| Agent IP showed 169.254.x.x | The agent registered with a link-local address | It still worked. Using my real LAN address would be cleaner |

This is the line I added to the agent's `ossec.conf`, inside the `<syscheck>` section, to turn on real-time monitoring:

```xml
<directories realtime="yes" check_all="yes">/opt/fim-test</directories>
```

## What I learned

- How the manager, indexer, dashboard, and agent work together.
- Order matters. The certificates have to exist before Wazuh starts.
- When something breaks, check the status and logs first instead of guessing.
- File monitoring needs real-time mode to catch quick changes.
- Wazuh alerts come with MITRE ATT&CK and NIST 800-53 tags, which connect small events to bigger security frameworks.
- A normal computer makes a lot of noise, so filtering matters.

## What I'd do next

- Use a separate machine for the server instead of running both on one laptop.
- Write my own detection rules.
- Try a Windows machine as the monitored endpoint.
- Map what I found to the NIST CSF 2.0 Detect function.

## Safety

I only tested on my own computer, and I only did harmless things: wrong passwords, a temporary user, and a temporary file. I blacked out my username and computer name in the screenshots.
