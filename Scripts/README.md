# Script Playbooks

These Playbooks run Python from a **Script node**: read a device's details or a
command's output, work something out, and pass the answer to the next node. They
can also run Ansible.

The scripts run in the **Script Sandbox**, a Docker container on a host of your
own. This page shows how to:

1. [Install the sandbox](#1-install-the-sandbox)
2. [Connect it to ThirdEye](#2-connect-it-to-thirdeye)
3. [Install lvi-script-sandbox-utils](#3-install-lvi-script-sandbox-utils)
4. [Write a script](#4-write-a-script)

To run Ansible playbooks, finish these steps, then see
[Ansible_Examples](Ansible_Examples/README.md).

## Examples in this folder

| Playbook | What it shows | Needs |
|---|---|---|
| Script - Ansible - Show Version | Run an Ansible playbook file | This library, Ansible |
| Script - Ansible - Show Version - Inline YAML | Run an Ansible playbook written in the script | This library, Ansible |
| Script - Ansible - Set SNMP Location | Pass a value to an Ansible playbook | This library, Ansible |
| Script - Ansible - Reset Interface | Shut down an interface and bring it back up | This library, Ansible |
| Script - Output Metadata | Show everything a script receives | Nothing extra |
| Script - List Device Properties | Read the device's properties | The older `logicvein` module |
| Script - Check Flash Capacity | Work out free space from command output | The older `logicvein` module |
| Script - Fix SNMP ACL | Build configuration commands from command output | The older `logicvein` module |
| Script - Meraki - Configure Z Series | Run a script file with rules set in the Playbook | Your own `scripts/apply_z_series_firewall_rules.py` (not included) |

- **This library** is `lvi-script-sandbox-utils`, installed in [step 3](#3-install-lvi-script-sandbox-utils).
  It doesn't include the older `logicvein` module; for new scripts, use this library.
- The Ansible examples that run a file show its text in a Memo node. Save that text in
  the sandbox's `scripts/ansible/` folder, under the name the script uses.
- **Reset Interface** cuts the connection if you give it the interface the device is
  reached through. Don't use it on that one.

## 1. Install the sandbox

You need a Linux host with Docker. ThirdEye must be able to reach it on port 2022,
and it must be able to reach ThirdEye over HTTPS.

Create a folder for the sandbox:

```bash
mkdir -p lvi_script_sandbox/scripts lvi_script_sandbox/packages
cd lvi_script_sandbox
```

| Folder on the host | What goes there |
|---|---|
| `scripts/` | Your own scripts, Ansible playbooks and certificates (`/shared` in the sandbox) |
| `packages/` | Installed Python packages (`/packages` in the sandbox) |

Save this as `docker-compose.yaml` in that folder:

```yaml
services:
  lvi-script-sandbox:
    image: harbor.logicvein.com/lvi/lvi-script-sandbox:latest
    container_name: lvi-script-sandbox
    read_only: true
    cap_add:
      - SYS_ADMIN
    security_opt:
      - no-new-privileges:true
    ports:
      - "2022:2022"
    tmpfs:
      - /tmp:size=1G
    volumes:
      - ./scripts:/shared:ro
      - ./packages:/packages
```

Start it:

```bash
docker compose up -d
```

## 2. Connect it to ThirdEye

1. **Change the sandbox's password.** The default is `sandbox`:

   ```bash
   ssh -p 2022 root@localhost passwd
   ```

2. **Turn on the Script nodes.** In ThirdEye's server settings, under
   **Script Executor**, enable the executor and enter the sandbox's hostname, port
   (`2022`) and password. The **Execute Script** and **Execute Existing Script**
   nodes then appear in the Playbook editor.

3. **Give the sandbox a ThirdEye API key.** Scripts need one to call the ThirdEye
   API, read device credentials or run Ansible:

   ```bash
   ssh -p 2022 root@localhost setkey <api key>
   ```

4. **If ThirdEye's certificate is self-signed** or from a private CA, save it in PEM
   format as `scripts/thirdeye-ca.pem`.

> **Security:** with the API key, any script in the sandbox can read your devices'
> credentials. Limit who can add scripts and Playbooks, give the key's user only the
> permissions it needs, and allow only ThirdEye and administrators to reach port 2022.

More about the container:
[Script Executor Container](https://docs.logicvein.com/manuals/thirdeye-en/playbooks/#script-executor-container)
in the ThirdEye manual.

## 3. Install lvi-script-sandbox-utils

[lvi-script-sandbox-utils](https://pypi.org/project/lvi-script-sandbox-utils/) is a
small Python library that handles a script's input and output for you. Install it with
the sandbox's own `pip`:

```bash
ssh -p 2022 root@localhost pip install lvi-script-sandbox-utils
```

To check it, make a Playbook with a Device Search node and this Execute Script node:

```python
import lvi_script_sandbox_utils as lvi

lvi.set(device_name=lvi.device.hostname, playbook=lvi.metadata.playbook)
```

Its output should show the device's hostname and the Playbook's name.

**To upgrade later**, delete the old version first, because the sandbox's `pip` doesn't
replace an installed package:

```bash
sudo rm -rf packages/lvi_script_sandbox_utils packages/lvi_script_sandbox_utils-*.dist-info
ssh -p 2022 root@localhost pip install lvi-script-sandbox-utils
```

## 4. Write a script

A Script node runs once for each device the Playbook runs on. This one follows a node
that ran a command on the device:

```python
import lvi_script_sandbox_utils as lvi

lines = lvi.get_result().splitlines()          # the previous node's output
lvi.log("read", len(lines), "lines")           # a debugging message

if not lines:
    lvi.fail("The previous node returned no output")

lvi.set(line_count=len(lines), device_model=lvi.device.model)
```

Later nodes can use the results as `{line_count}` and `{device_model}`.

| To do this | Use |
|---|---|
| Read the previous node's output | `lvi.get_result()` |
| Read the device | `lvi.device.hostname`, `.ipAddress`, `.model`, `.osVersion`, `.serialNumber`, ... |
| Read a Playbook variable or replacement value | `lvi.get("name")`, or `lvi.get("name", default="")` |
| Read details of the run | `lvi.metadata.playbook`, `.executor`, `.execution_id`, ... |
| Return variables to the Playbook | `lvi.set(name=value, ...)` |
| Return plain text | `lvi.set_raw(text)` |
| Fail the node with a message | `lvi.fail("why")` |
| Keep a debugging message | `lvi.log("message")`, returned as `script_log` |
| Call the ThirdEye API | `lvi.call_api("Service.method", name=value)` |
| Get the device's credentials | `lvi.get_credentials()` |
| Run an Ansible playbook | `lvi.run_ansible("playbook.yml")`, see [Ansible_Examples](Ansible_Examples/README.md) |

Three rules:

- **Return results once, at the end.** Call `lvi.set()` or `lvi.set_raw()` a single
  time, with everything the Playbook needs.
- **Don't use `print()`.** Extra output breaks the results, and anything written to
  stderr fails the node. Use `lvi.log()`.
- **Variables are text.** Convert numbers yourself: `int(lvi.get("threshold"))`.

## If something goes wrong

| What you see | What to do |
|---|---|
| `No module named 'lvi_script_sandbox_utils'` | Install the library ([step 3](#3-install-lvi-script-sandbox-utils)) |
| The node fails with no message | The script wrote to stderr: replace `print()` with `lvi.log()`, and check the library is installed |
| `API_HOST and API_KEY aren't set` | Give the sandbox an API key ([step 2](#2-connect-it-to-thirdeye)) |
| `CERTIFICATE_VERIFY_FAILED` | Save ThirdEye's certificate as `scripts/thirdeye-ca.pem` |
| A long script stops with no result | Scripts are stopped after 120 seconds. Set `SCRIPT_TIMEOUT` (for example `30m`) under `environment:` in `docker-compose.yaml`, then run `docker compose up -d` |

These examples are provided as is and aren't covered by technical support. See the
[terms of use](../README.md#terms-of-use), and test on a lab device first.
