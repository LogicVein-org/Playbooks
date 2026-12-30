# Script Playbooks

This page is for **netLD/ThirdEye**, referred to as **netLD** in the rest of this
document.

These Playbooks run Python from a **Script node**: read a device's details or a
command's output, work something out, and pass the answer to the next node. They
can also run Ansible.

The scripts run in the **Script Sandbox**, a Docker container on a host of your
own. This page shows how to:

- [Script Playbooks](#script-playbooks)
  - [Examples in this folder](#examples-in-this-folder)
  - [1. Install the sandbox](#1-install-the-sandbox)
  - [2. Connect it to netLD](#2-connect-it-to-netld)
  - [3. Install lvi-script-sandbox-utils](#3-install-lvi-script-sandbox-utils)
  - [4. Write a script](#4-write-a-script)
  - [If something goes wrong](#if-something-goes-wrong)

To run Ansible playbooks, finish these steps, then see
[Ansible_Examples](Ansible_Examples/README.md).

## Examples in this folder

| Playbook | What it shows |
|---|---|
| [list_device_properties](list_device_properties.json) | Read the device's properties, and use one in the next node |
| [output_metadata](output_metadata.json) | Show everything a script receives |
| [output_metadata_plain_python](output_metadata_plain_python.json) | The same without the library: read `in.json`, the file the sandbox passes to each script |
| [check_flash_capacity](check_flash_capacity.json) | Work out free space from command output, and save it in custom fields |
| [fix_snmp_acl](fix_snmp_acl.json) | Compare the stored configuration with the correct ACL, and fix the device if it differs |
| [compare_before_and_after](compare_before_and_after.json) | Make a change, then report the interfaces and OSPF or BGP neighbors that stopped working |
| [describe_interfaces_from_neighbors](describe_interfaces_from_neighbors.json) | Write a command for each interface: its description, from the CDP or LLDP neighbor on it |
| [find_unused_switch_ports](find_unused_switch_ports.json) | Work out from dates and counters which ports nothing has used for 90 days, and shut them down if asked |
| [audit_access_lists](audit_access_lists.json) | Find access list rules that never match, or that permit everything, and raise a compliance violation |
| [trace_host_to_switch_port](trace_host_to_switch_port.json) | Ask the netLD API which switch port an IP address is on, and post it to chat |

- In netLD their names start with **Script -**, such as **Script - Check Flash
  Capacity**.
- All but the plain Python one use `lvi-script-sandbox-utils`, installed in
  [step 3](#3-install-lvi-script-sandbox-utils).
- The Ansible examples are in [Ansible_Examples](Ansible_Examples/README.md).
- **Choose your own devices** in the Device Search node before running one.
- **fix_snmp_acl** changes the device. Put your own ACL in its script first. If you
  change the ACL's name, change it in the **Do Commands Contain ACL?** node too, or
  the fix isn't sent.
- **check_flash_capacity** overwrites custom fields on every device it runs on. Choose
  which ones in its **Set Custom Fields** node first.
- **output_metadata_plain_python** prints the input as Python text. A script's plain
  printed text becomes the node's `{result}`; to return named variables, print JSON
  or use the library.
- **compare_before_and_after** runs the commands in its `change_commands` input, with `;`
  between them. The default, `show clock`, changes nothing.
- **describe_interfaces_from_neighbors** and **find_unused_switch_ports** only show what
  they would do until you set `dry_run` to `false` in the Device Search node. Read that
  first: find_unused_switch_ports shuts ports down.
- **describe_interfaces_from_neighbors** and **trace_host_to_switch_port** use the netLD
  API, so the sandbox needs an API key. They read the neighbors, ARP and MAC tables netLD
  has already collected, so those must be up to date.
- **trace_host_to_switch_port** looks for one host: pick a single device, any one in the
  network to search, or it posts the same answer once for each device.
- **Set your own address or webhook** in the Send Results or Post to Chat node.

## 1. Install the sandbox

You need a Linux host with Docker. netLD must be able to reach it on port 2022,
and it must be able to reach netLD over HTTPS.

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

## 2. Connect it to netLD

1. **Change the sandbox's password.** The default is `sandbox`:

   ```bash
   ssh -p 2022 root@localhost passwd
   ```

2. **Turn on the Script nodes.** In netLD's server settings, under
   **Script Executor**, enable the executor and enter the sandbox's hostname, port
   (`2022`) and password. The **Execute Script** and **Execute Existing Script**
   nodes then appear in the Playbook editor.

3. **Give the sandbox a netLD API key.** Scripts need one to call the netLD
   API, read device credentials or run Ansible:

   ```bash
   ssh -p 2022 root@localhost setkey <api key>
   ```

4. **If netLD's certificate is self-signed** or from a private CA, save it in PEM
   format as `scripts/netld-ca.pem`. Use exactly that name: the library looks for it.
   (`thirdeye-ca.pem` works too). If both are there, `netld-ca.pem` is used.)

   In a lab, you can skip the certificate check instead. Call this in the script
   before anything that uses the netLD API, such as `lvi.get_credentials()` or
   `lvi.run_ansible()`:

   ```python
   lvi.api_verify_tls(False)
   ```

   Without the check, anyone who can intercept the connection to netLD gets the API
   key and any device credentials the script reads, so don't use this in production.

> **Security:** with the API key, any script in the sandbox can read your devices'
> credentials. Limit who can add scripts and Playbooks, give the key's user only the
> permissions it needs, and allow only netLD and administrators to reach port 2022.

More about the container:
[Script Executor Container](https://docs.logicvein.com/manuals/thirdeye-en/playbooks/#script-executor-container)
in the netLD manual.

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
| Call the netLD API | `lvi.call_api("Service.method", name=value)` |
| Get the device's credentials | `lvi.get_credentials()` |
| Run an Ansible playbook | `lvi.run_ansible("playbook.yml")`, see [Ansible_Examples](Ansible_Examples/README.md) |

Three rules:

- **Return results once, at the end.** Call `lvi.set()` or `lvi.set_raw()` a single
  time, with everything the Playbook needs.
- **Don't mix in `print()`.** Extra text spoils the results `lvi.set()` sends, and
  anything written to stderr fails the node. Use `lvi.log()`.
- **Variables are text.** Convert numbers yourself: `int(lvi.get("threshold"))`.

## If something goes wrong

| What you see | What to do |
|---|---|
| `No module named 'lvi_script_sandbox_utils'` | Install the library ([step 3](#3-install-lvi-script-sandbox-utils)) |
| The node fails with no message | The script wrote to stderr: replace `print()` with `lvi.log()`, and check the library is installed |
| `API_HOST and API_KEY aren't set` | Give the sandbox an API key ([step 2](#2-connect-it-to-netld)) |
| `CERTIFICATE_VERIFY_FAILED` | Save netLD's certificate as `scripts/netld-ca.pem`, or, in a lab, call `lvi.api_verify_tls(False)` first ([step 2](#2-connect-it-to-netld)) |
| A long script stops with no result | Scripts are stopped after 120 seconds. Set `SCRIPT_TIMEOUT` (for example `30m`) under `environment:` in `docker-compose.yaml`, then run `docker compose up -d` |

These examples are provided as is and aren't covered by technical support. See the
[terms of use](../README.md#terms-of-use), and test on a lab device first.
