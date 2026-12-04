# Evaluation day checklist

Runbook for deploying Cloud-1 from scratch in front of the evaluator.
The inventory is the only file that changes between deployments: that is the portability proof.
Full requirement checks: [`docs/subject-checklist.md`](docs/subject-checklist.md).

## Before the evaluation

- [ ] About 45 minutes before: deploy one instance from a fresh clone and leave it untouched. It is the fallback if the live run fails (DNS, rate limits).
- [ ] Vault password at hand (password manager).
- [ ] Both DuckDNS subdomains exist (`ft-cloud`, `ft-cloud-b`) in your DuckDNS account.
- [ ] SSH key loaded: `ssh-add ~/.ssh/cloud1` if it has a passphrase.
- [ ] OpenStack credentials sourced in a terminal; `openstack token issue` works.

## Live deployment

1. [ ] **Owner login:** log into the OVH console with your own account. The subject stops the defense otherwise.
2. [ ] **Fresh clone**, to prove everything is in the repository:
   ```bash
   git clone https://github.com/beeguy74/cloud-k3s && cd cloud-k3s
   uv sync
   ```
3. [ ] **Fresh instances**, clean Ubuntu 22.04, nothing done by hand:
   ```bash
   openstack server create --flavor d2-4 --image "Ubuntu 22.04" --key-name cloud1-key --network Ext-Net --wait cloud1-a
   openstack server create --flavor d2-4 --image "Ubuntu 22.04" --key-name cloud1-key --network Ext-Net --wait cloud1-b
   openstack server list -c Name -c Networks
   ```
4. [ ] **Inventory** from the example, with the new IPs:
   ```bash
   cp inventory.example.ini inventory.ini
   ```
   Final shape (one DuckDNS domain per host):
   ```ini
   [cloud1]
   cloud1-a ansible_host=<IP-A> domain=ft-cloud.duckdns.org
   cloud1-b ansible_host=<IP-B> domain=ft-cloud-b.duckdns.org
   ```
5. [ ] **Vault password file** `.vault_pass` in the repository root (git-ignored). The encrypted vault is already committed.
6. [ ] **Host keys** of the new servers:
   ```bash
   ssh-keyscan -H <IP-A> <IP-B> >> ~/.ssh/known_hosts
   ```
   On `REMOTE HOST IDENTIFICATION HAS CHANGED` (reused IP): `ssh-keygen -R <IP>`.
7. [ ] **Deploy**, one command, both hosts in parallel, with trusted certificates:
   ```bash
   uv run ansible-playbook site.yml -e acme_staging=false
   ```
8. [ ] **Idempotency:** run the same command again; the recap shows `changed=0` on both hosts.
9. [ ] **Verify** (start the port scan first, it takes several minutes):
   - [ ] `nmap -p- <IP>` from outside: only 22, 80, 443 open.
   - [ ] `nc -zv <IP> 3306` fails.
   - [ ] `curl -v https://<domain>` succeeds without `-k`; `curl -I http://<domain>` redirects to HTTPS.
   - [ ] `/` is WordPress, `/phpmyadmin/` is phpMyAdmin; the `wp_*` tables are visible; WordPress admin login works.
   - [ ] `docker compose ps` on a host: one process per container, only nginx publishes ports.
   - [ ] Create a post with an image and a new user, `sudo reboot`, everything is back.
   - [ ] `git grep -iE 'password|secret|token'` shows only variable names; the vault file starts with `$ANSIBLE_VAULT`.
   - [ ] Show the roles and the README AI-usage section.
10. [ ] **Cleanup:** delete both instances; `openstack server list` shows no `cloud1-` instance.
    ```bash
    openstack server delete --wait cloud1-a cloud1-b
    ```

## If the evaluator provides the server

Same steps from 4 on: put its IP in `inventory.ini`.
If its login user is not `ubuntu`, override it on that host's line, for example `ansible_user=root`, and set the key with `ansible_ssh_private_key_file=`.
