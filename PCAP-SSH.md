
### Transfer the PCAP from Kali Linux to Ryoku (Arch Linux) Using SSH

**Objective:** Transfer a copy of `TP-Home.pcapng` from Kali Linux to the host machine securely using SSH and SCP.

#### Step 1 — Install OpenSSH on the Arch host

Open a terminal on Ryoku (Arch Linux):

```bash
sudo pacman -S openssh
```

OpenSSH provides the SSH server and client tools. To receive a file over SCP, the Arch host must run an SSH server.

#### Step 2 — Start the SSH server on Arch

```bash
sudo systemctl enable --now sshd
```

Check its status:

```bash
systemctl status sshd
```

The service should be active. If a firewall is enabled on Arch, ensure it allows SSH connections on TCP port `22` from your lab environment.

#### Step 3 — Find the Arch host's IP address

On Ryoku, run:

```bash
ip -4 addr
```

Identify the address of the interface reachable from Kali. Do not assume that the host's IP is the same as one of the VMs' internal IPs.

If the host and Kali cannot reach each other through the selected network, configure an appropriate reachable VirtualBox network before continuing.

#### Step 4 — Copy the capture from Kali to Arch

On Kali Linux, confirm that the capture exists:

```bash
ls -lh ~/Desktop/TP-Home.pcapng
```

Then run the following, replacing `ARCH_IP` with the host IP found in the previous step:

```bash
scp ~/Desktop/TP-Home.pcapng \
  abdou_ilyes@ARCH_IP:/home/abdou_ilyes/
```

Replace the username and destination path if your Arch account uses a different username or home directory.

On the first connection, SSH may ask you to verify the host's fingerprint. Confirm it against the fingerprint on your Arch host before accepting it. Enter the Arch user's password if prompted.

#### Step 5 — Verify the transferred file on Arch

On Ryoku:

```bash
ls -lh ~/TP-Home.pcapng
```

Optionally, compare SHA-256 checksums on both machines to verify the copy.

Run this command on Kali:

```bash
sha256sum ~/Desktop/TP-Home.pcapng
```

Then run this command on Arch:

```bash
sha256sum ~/TP-Home.pcapng
```

The hashes should match.

**Result:** The PCAP can be transferred from Kali to the Arch host using an encrypted SSH connection. Record the transfer as completed only after confirming that the file exists on Arch.

**Privacy note:** PCAP files may contain IP addresses, session cookies, credentials, or other private data. Review and sanitize captures before sharing them publicly.
