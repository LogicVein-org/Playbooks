# Ansible Examples

This page is for **netLD/ThirdEye**, referred to as **netLD** in the rest of this
document.

209 ready-made Ansible playbooks for network devices, each with a LogicVein Playbook
that runs it. They cover reports, compliance checks, configuration changes,
troubleshooting and OS upgrades.

- [What's in this folder](#whats-in-this-folder)
- [Set up](#set-up)
- [Run an example](#run-an-example)
- [Run your own Ansible playbook](#run-your-own-ansible-playbook)
- [Complete OS upgrades](#complete-os-upgrades)
- [If something goes wrong](#if-something-goes-wrong)
- [All the examples](#all-the-examples)

> **Two kinds of "playbook":** a **LogicVein Playbook** is the workflow you build in
> netLD. An **Ansible playbook** is a YAML file of tasks. Here, a Script node in the
> first runs the second.

## What's in this folder

| Folder | Contents | Where it goes |
|---|---|---|
| [`ansible/`](ansible) | The Ansible playbooks (`.yml` or `.yaml`) and their settings, `ansible.cfg` | The sandbox's `scripts/ansible/` folder |
| [`logicvein/`](logicvein) | The LogicVein Playbooks (`.json`): one for each Ansible playbook, five that run a whole OS upgrade, and one with its YAML in the script | Import into netLD |

A pair has the same name: `logicvein/multi_show_version.json` runs
`ansible/multi_show_version.yml`. Except for the [short
examples](#short-examples), the start of the name is the platform:

| Name starts with | Devices |
|---|---|
| `cisco_ios_` | Cisco IOS and IOS-XE |
| `nxos_` | Cisco Nexus (NX-OS) |
| `asa_` | Cisco ASA |
| `ciscosmb_` | Cisco Small Business (CBS, SG) |
| `eos_` | Arista EOS |
| `junos_` | Juniper Junos |
| `routeros_` | MikroTik RouterOS |
| `bigip_` | F5 BIG-IP |
| `arubaoss_` | ArubaOS-Switch (HP ProCurve) |
| `aruba_` | Aruba wireless controllers |
| `exos_`, `voss_` | Extreme Networks EXOS and VOSS |
| `multi_` | Several of these; each says which |

## Set up

First [install the sandbox, connect it to netLD and install
lvi-script-sandbox-utils](../README.md), including the API key. Then run these from the
`lvi_script_sandbox` folder on the sandbox's host.

### 1. Install Ansible

```bash
ssh -p 2022 root@localhost pip install ansible ansible-pylibssh
```

This covers Cisco IOS, NX-OS and Small Business, Arista, MikroTik and F5.

<details>
<summary><b>Cisco ASA, Juniper, ArubaOS-Switch, Aruba controllers and Extreme need one more step</b></summary>

The `ansible` package doesn't include the Ansible collections for these. Install the
ones you need from the sandbox's host, which needs Python 3:

```bash
python3 -m venv .venv
.venv/bin/pip install ansible-core
```

Then use one of these two methods, for the kinds of device you have. With either, you can
ignore a warning that `packages` isn't in the configured collections paths.

**Method 1: from Ansible Galaxy**

```bash
# Cisco ASA
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages cisco.asa

# Juniper Junos (both are needed)
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages \
  junipernetworks.junos juniper.device

# ArubaOS-Switch (HP ProCurve)
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages \
  arubanetworks.aos_switch

# Aruba wireless controllers, Extreme EXOS and VOSS
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages community.network
```

**Method 2: from GitHub**, in case Galaxy is unavailable. The host also needs `git`.

```bash
# Cisco ASA
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages \
  git+https://github.com/ansible-collections/cisco.asa.git,v7.0.0

# Juniper Junos (both are needed)
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages \
  git+https://github.com/ansible-collections/junipernetworks.junos.git,v11.0.0 \
  "git+https://github.com/Juniper/ansible-junos-stdlib.git#/ansible_collections/juniper/device,v2.0.3"

# ArubaOS-Switch (HP ProCurve)
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages \
  git+https://github.com/aruba/aos-switch-ansible-collection.git,v1.7.0

# Aruba wireless controllers, Extreme EXOS and VOSS
sudo .venv/bin/ansible-galaxy collection install --no-deps -p ./packages \
  git+https://github.com/ansible-collections/community.network.git,5.1.0
```

Juniper configuration changes also need NETCONF: run
`ssh -p 2022 root@localhost pip install ncclient`, and
`set system services netconf ssh` on the devices.

</details>

### 2. Copy the Ansible playbooks

```bash
git clone https://github.com/LogicVein-org/Playbooks.git
mkdir -p scripts/ansible
cp Playbooks/Scripts/Ansible_Examples/ansible/* scripts/ansible/
```

If you already have a `scripts/ansible/ansible.cfg`, keep a copy first: this replaces it.

### 3. Add your devices' host keys

Ansible connects only to devices whose SSH host key it knows. Collect the keys, with your
own devices' addresses, and check they are right before trusting them:

```bash
ssh-keyscan 192.0.2.10 192.0.2.11 >> scripts/ansible/known_hosts
```

Add this line under `volumes:` in `docker-compose.yaml`, then run `docker compose up -d`:

```yaml
      - ./scripts/ansible/known_hosts:/home/sandbox/.ssh/known_hosts:ro
```

In a lab, you can skip the check by uncommenting `host_key_checking = False` in
`scripts/ansible/ansible.cfg`. Don't do that in production: someone who intercepts the
connection would get the device's password.

## Run an example

Start with a report, which changes nothing:

1. In netLD, import `logicvein/multi_show_version.json`. It appears as
   **Ansible - Multi-vendor - Report the software version**.
2. Open its Device Search node and pick a device. It starts empty, so nothing runs on
   devices you didn't choose. netLD must have backed up or logged in to the device
   before: Ansible uses the same credentials.
3. Run it. The Script node returns `version`, `model`, `serial_number` and more.

Except for the [short examples](#short-examples), every one has a Memo node, **About**,
saying what it does, what it needs and what it returns. Set its inputs, if it has any, as replacement values in the Device Search node.

**Changes are a dry run until you say otherwise**, except in the
[short examples](#short-examples). The others that change a device have a
`dry_run` input, set to `true`: they report what they would change and change nothing.
Check the result, then set `dry_run` to `false` to apply it.

**Compliance checks** return `compliant` and `violations`, and raise a compliance
violation in netLD when the device doesn't comply.

> Change the example values (addresses, VLANs, names) to your own, and try each example
> on a lab device first. They have been tested against recorded device output, not on
> every model and software version.

## Run your own Ansible playbook

`lvi.run_ansible()` runs an Ansible playbook on the Playbook's device. It gets the
device's address, type and credentials from LogicVein, so you need no inventory file and
no passwords.

**1. Save the Ansible playbook** as `scripts/ansible/show_clock.yml` on the sandbox's host.
Use `hosts: all`: each run has just one device.

```yaml
- hosts: all
  gather_facts: false
  tasks:
    - name: Show clock
      cisco.ios.ios_command:
        commands: show clock
```

**2. Make a LogicVein Playbook** with a Device Search node and an Execute Script node:

```python
import lvi_script_sandbox_utils as lvi

result = lvi.run_ansible("show_clock.yml")
if not result.ok:
    lvi.fail(result.message)

clock = result.task("Show clock")["result"]["stdout"][0]
lvi.set(clock=clock, **result.to_globals())
```

- `result.ok` is `False` if a task failed, and `result.message` says why.
- `result.task("Show clock")` finds a task by its name in the YAML.
- `result.to_globals()` adds `ansible_ok`, `ansible_changed`, `ansible_stats` and
  `ansible_message`.

**Short playbooks can go in the script itself**, with no file to copy:

```python
result = lvi.run_ansible("""
- hosts: all
  gather_facts: false
  tasks:
    - name: Show clock
      cisco.ios.ios_command:
        commands: show clock
""")
```

**Useful options:**

| To do this | Write |
|---|---|
| Pass values to the Ansible playbook | `lvi.run_ansible("set_location.yml", {"location": lvi.get("location")})` |
| Preview a change without making it | `lvi.run_ansible("set_location.yml", check=True)` |
| Reach a device behind a netLD Bridge | `lvi.run_ansible("show_clock.yml", connection="netld")` |
| Connect to an old device that needs old SSH algorithms | `lvi.run_ansible("show_clock.yml", legacy_ssh=True)` |
| Allow more than 90 seconds | `lvi.run_ansible("show_clock.yml", timeout=300)`, with a longer `SCRIPT_TIMEOUT` on the sandbox |

### Short examples

Four small examples, for Cisco IOS and IOS-XE, show the same things in netLD. They are
simpler than the rest, and good ones to copy from:

| Playbook | Ansible playbook | What it shows |
|---|---|---|
| [show_version](logicvein/show_version.json) | [show_version.yaml](ansible/show_version.yaml) | Run an Ansible playbook file |
| [show_version_inline](logicvein/show_version_inline.json) | In the script | Run an Ansible playbook written in the script |
| [set_snmp_location](logicvein/set_snmp_location.json) | [set_snmp_location.yaml](ansible/set_snmp_location.yaml) | Pass a value to an Ansible playbook |
| [reset_interface](logicvein/reset_interface.json) | [reset_interface.yaml](ansible/reset_interface.yaml) | Shut down an interface and bring it back up |

- In netLD their names start with **Script - Ansible**.
- Choose your own devices in the Device Search node before running one.
- **Set SNMP Location** and **Reset Interface** change the device straight away: they
  have no `dry_run`.
- **Reset Interface** cuts the connection if you give it the interface the device is
  reached through. Don't use it on that one.

## Complete OS upgrades

Five LogicVein Playbooks run a whole upgrade: check the device, upload the image, verify
it, install it, reload, and check the new version.

| Playbook | For |
|---|---|
| [cisco_ios_os_upgrade](logicvein/cisco_ios_os_upgrade.json) | Cisco IOS (bundle mode) |
| [cisco_ios_xe_os_upgrade](logicvein/cisco_ios_xe_os_upgrade.json) | Cisco IOS-XE in INSTALL mode (Catalyst 9000) |
| [nxos_os_upgrade](logicvein/nxos_os_upgrade.json) | Cisco Nexus |
| [cisco_ios_c2950_os_upgrade](logicvein/cisco_ios_c2950_os_upgrade.json) | Cisco Catalyst 2950 |
| [cisco_ios_c2950_os_upgrade_inline](logicvein/cisco_ios_c2950_os_upgrade_inline.json) | The same, with the Ansible playbooks written in its Script nodes |

Before you run one:

- **Read its About memo, and have console access to the device.** An upgrade reloads it.
  The Catalyst 2950 needs the most care: its flash holds one image, so the old one may be
  deleted before the new one is in place.
- **Pick the image** in the **OS Image** node, and set `image_file` and `expected_md5`.
- **`dry_run` is `true` at first.** It still uploads and verifies the image (except on the
  Catalyst 2950, where it stops before the upload), but doesn't install or reload.
- **For IOS-XE, raise the sandbox's limits.** Add this under the service in
  `docker-compose.yaml`, then run `docker compose up -d`:

  ```yaml
      environment:
        SCRIPT_TIMEOUT: 30m
        WORKSPACE_TIMEOUT: 2h
  ```

## If something goes wrong

| What you see | What to do |
|---|---|
| `Ansible isn't installed in the sandbox` | [Install Ansible](#1-install-ansible) |
| `The Ansible collection ... isn't installed` | Add the collection for that device, under [Install Ansible](#1-install-ansible) |
| `Playbook ... wasn't found` | Copy the file to `scripts/ansible/` on the sandbox's host |
| `LogicVein has no successful login to ...` | Back up the device in netLD once, so it has working credentials |
| A host key error | [Add the device's host key](#3-add-your-devices-host-keys) |
| `Timeout connecting to ...` | The sandbox can't reach the device. If it is behind a netLD Bridge, use `connection="netld"` |
| `kex error : no match for method ...` | The device is old: use `legacy_ssh=True` |
| `No Ansible network_os is known for ...` | Name it yourself: `network_os="vyos.vyos.vyos"` |

These examples are provided as is and aren't covered by technical support. See the
[terms of use](../../README.md#terms-of-use).

## All the examples

Click a category to open it. The four [short examples](#short-examples) are listed above.

<details>
<summary><b>Inventory and reports</b> (35)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| multi_get_snmp_location | [Playbook](logicvein/multi_get_snmp_location.json), [YAML](ansible/multi_get_snmp_location.yml) | Multi-vendor | Read the SNMP location (any supported platform) |
| multi_interface_summary | [Playbook](logicvein/multi_interface_summary.json), [YAML](ansible/multi_interface_summary.yml) | Multi-vendor | Summarize interface status (any supported platform) |
| multi_lldp_cdp_neighbors | [Playbook](logicvein/multi_lldp_cdp_neighbors.json), [YAML](ansible/multi_lldp_cdp_neighbors.yml) | Multi-vendor | Report CDP and LLDP neighbors (any supported platform) |
| multi_mac_address_table | [Playbook](logicvein/multi_mac_address_table.json), [YAML](ansible/multi_mac_address_table.yml) | Multi-vendor | Report the MAC address table (Cisco IOS / NX-OS, Arista EOS, Juniper) |
| multi_show_version | [Playbook](logicvein/multi_show_version.json), [YAML](ansible/multi_show_version.yml) | Multi-vendor | Report the software version, model, serial number and uptime (any supported platform except F5) |
| multi_uptime_report | [Playbook](logicvein/multi_uptime_report.json), [YAML](ansible/multi_uptime_report.yml) | Multi-vendor | Report uptime and the last reload reason (any supported platform) |
| aruba_system_report | [Playbook](logicvein/aruba_system_report.json), [YAML](ansible/aruba_system_report.yml) | Aruba Controller | Report the system (Aruba wireless controller, ArubaOS 6/8) |
| arubaoss_system_report | [Playbook](logicvein/arubaoss_system_report.json), [YAML](ansible/arubaoss_system_report.yml) | ArubaOS-Switch | Report the system (ArubaOS-Switch / HP ProCurve) |
| asa_resource_usage_report | [Playbook](logicvein/asa_resource_usage_report.json), [YAML](ansible/asa_resource_usage_report.yml) | ASA | Report ASA load: connections, translations, CPU and memory (Cisco ASA) |
| asa_vpn_sessions_report | [Playbook](logicvein/asa_vpn_sessions_report.json), [YAML](ansible/asa_vpn_sessions_report.yml) | ASA | Report VPN session counts (Cisco ASA) |
| bigip_system_report | [Playbook](logicvein/bigip_system_report.json), [YAML](ansible/bigip_system_report.yml) | F5 BIG-IP | Report the system, version and HA state (F5 BIG-IP) |
| cisco_ios_eigrp_neighbors_report | [Playbook](logicvein/cisco_ios_eigrp_neighbors_report.json), [YAML](ansible/cisco_ios_eigrp_neighbors_report.yml) | Cisco IOS | Report EIGRP neighbors (Cisco IOS / IOS-XE) |
| cisco_ios_err_disabled_ports_report | [Playbook](logicvein/cisco_ios_err_disabled_ports_report.json), [YAML](ansible/cisco_ios_err_disabled_ports_report.yml) | Cisco IOS | Report error-disabled ports (Cisco IOS / IOS-XE) |
| cisco_ios_flash_capacity_report | [Playbook](logicvein/cisco_ios_flash_capacity_report.json), [YAML](ansible/cisco_ios_flash_capacity_report.yml) | Cisco IOS | Report flash capacity and the images on it (Cisco IOS / IOS-XE) |
| cisco_ios_hsrp_status_report | [Playbook](logicvein/cisco_ios_hsrp_status_report.json), [YAML](ansible/cisco_ios_hsrp_status_report.yml) | Cisco IOS | Report HSRP group state (Cisco IOS / IOS-XE) |
| cisco_ios_interface_errors_report | [Playbook](logicvein/cisco_ios_interface_errors_report.json), [YAML](ansible/cisco_ios_interface_errors_report.yml) | Cisco IOS | Report interfaces with errors (Cisco IOS / IOS-XE) |
| cisco_ios_interface_ip_mac_report | [Playbook](logicvein/cisco_ios_interface_ip_mac_report.json), [YAML](ansible/cisco_ios_interface_ip_mac_report.yml) | Cisco IOS | Report each routed interface's IP and MAC address (Cisco IOS / IOS-XE) |
| cisco_ios_inventory_report | [Playbook](logicvein/cisco_ios_inventory_report.json), [YAML](ansible/cisco_ios_inventory_report.yml) | Cisco IOS | Report the hardware inventory (Cisco IOS / IOS-XE) |
| cisco_ios_poe_report | [Playbook](logicvein/cisco_ios_poe_report.json), [YAML](ansible/cisco_ios_poe_report.yml) | Cisco IOS | Report PoE power use (Cisco IOS / IOS-XE) |
| cisco_ios_spanning_tree_root_report | [Playbook](logicvein/cisco_ios_spanning_tree_root_report.json), [YAML](ansible/cisco_ios_spanning_tree_root_report.yml) | Cisco IOS | Report the spanning-tree root for each VLAN (Cisco IOS / IOS-XE) |
| cisco_ios_system_report | [Playbook](logicvein/cisco_ios_system_report.json), [YAML](ansible/cisco_ios_system_report.yml) | Cisco IOS | Report the system (Cisco IOS / IOS-XE) |
| cisco_ios_trunk_report | [Playbook](logicvein/cisco_ios_trunk_report.json), [YAML](ansible/cisco_ios_trunk_report.yml) | Cisco IOS | Report the trunk ports (Cisco IOS / IOS-XE) |
| cisco_ios_unused_ports_report | [Playbook](logicvein/cisco_ios_unused_ports_report.json), [YAML](ansible/cisco_ios_unused_ports_report.yml) | Cisco IOS | Find unused switch ports (Cisco IOS / IOS-XE) |
| cisco_ios_vlan_report | [Playbook](logicvein/cisco_ios_vlan_report.json), [YAML](ansible/cisco_ios_vlan_report.yml) | Cisco IOS | Report the VLANs (Cisco IOS / IOS-XE) |
| cisco_ios_vrf_interfaces_report | [Playbook](logicvein/cisco_ios_vrf_interfaces_report.json), [YAML](ansible/cisco_ios_vrf_interfaces_report.yml) | Cisco IOS | List the interfaces in a VRF (Cisco IOS / IOS-XE) |
| ciscosmb_system_report | [Playbook](logicvein/ciscosmb_system_report.json), [YAML](ansible/ciscosmb_system_report.yml) | Cisco SMB | Report the system (Cisco Small Business: CBS, SG) |
| eos_interface_errors_report | [Playbook](logicvein/eos_interface_errors_report.json), [YAML](ansible/eos_interface_errors_report.yml) | EOS | Report interfaces with errors (Arista EOS) |
| exos_system_report | [Playbook](logicvein/exos_system_report.json), [YAML](ansible/exos_system_report.yml) | EXOS | Report the system (Extreme Networks EXOS) |
| junos_interfaces_down_report | [Playbook](logicvein/junos_interfaces_down_report.json), [YAML](ansible/junos_interfaces_down_report.yml) | Junos | Report interfaces that are enabled but down (Juniper Junos) |
| junos_routing_engine_status | [Playbook](logicvein/junos_routing_engine_status.json), [YAML](ansible/junos_routing_engine_status.yml) | Junos | Report the routing engines' state (Juniper Junos) |
| nxos_interface_errors_report | [Playbook](logicvein/nxos_interface_errors_report.json), [YAML](ansible/nxos_interface_errors_report.yml) | NX-OS | Report interfaces with errors (Cisco NX-OS) |
| routeros_export_config | [Playbook](logicvein/routeros_export_config.json), [YAML](ansible/routeros_export_config.yml) | RouterOS | Export the configuration as text (MikroTik RouterOS) |
| routeros_health_report | [Playbook](logicvein/routeros_health_report.json), [YAML](ansible/routeros_health_report.yml) | RouterOS | Report router health (MikroTik RouterOS) |
| routeros_interface_report | [Playbook](logicvein/routeros_interface_report.json), [YAML](ansible/routeros_interface_report.yml) | RouterOS | Report interfaces and their state (MikroTik RouterOS) |
| voss_system_report | [Playbook](logicvein/voss_system_report.json), [YAML](ansible/voss_system_report.yml) | VOSS | Report the system (Extreme Networks VOSS / Fabric Engine) |

</details>

<details>
<summary><b>Health and compliance checks</b> (33)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| multi_check_config_lines | [Playbook](logicvein/multi_check_config_lines.json), [YAML](ansible/multi_check_config_lines.yml) | Multi-vendor | Check required and forbidden configuration lines (any supported platform) |
| multi_check_ntp_sync | [Playbook](logicvein/multi_check_ntp_sync.json), [YAML](ansible/multi_check_ntp_sync.yml) | Multi-vendor | Check the clock is synchronized to NTP (any supported platform) |
| multi_check_software_version | [Playbook](logicvein/multi_check_software_version.json), [YAML](ansible/multi_check_software_version.yml) | Multi-vendor | Check the software version against a standard (any supported platform) |
| multi_ping_test | [Playbook](logicvein/multi_ping_test.json), [YAML](ansible/multi_ping_test.yml) | Multi-vendor | Ping destinations from the device (any supported platform) |
| aruba_ap_status_check | [Playbook](logicvein/aruba_ap_status_check.json), [YAML](ansible/aruba_ap_status_check.yml) | Aruba Controller | Check that every access point is up (Aruba wireless controller) |
| asa_check_failover | [Playbook](logicvein/asa_check_failover.json), [YAML](ansible/asa_check_failover.yml) | ASA | Check ASA failover health (Cisco ASA) |
| asa_check_hardening | [Playbook](logicvein/asa_check_hardening.json), [YAML](ansible/asa_check_hardening.yml) | ASA | Check an ASA against a hardening baseline (Cisco ASA) |
| bigip_ha_status_check | [Playbook](logicvein/bigip_ha_status_check.json), [YAML](ansible/bigip_ha_status_check.yml) | F5 BIG-IP | Check HA failover and config sync (F5 BIG-IP) |
| bigip_ssl_cert_expiry | [Playbook](logicvein/bigip_ssl_cert_expiry.json), [YAML](ansible/bigip_ssl_cert_expiry.yml) | F5 BIG-IP | Find SSL certificates that expire soon (F5 BIG-IP) |
| cisco_ios_check_access_port_protection | [Playbook](logicvein/cisco_ios_check_access_port_protection.json), [YAML](ansible/cisco_ios_check_access_port_protection.yml) | Cisco IOS | Check spanning-tree edge protection on access ports (Cisco IOS / IOS-XE) |
| cisco_ios_check_cpu_memory | [Playbook](logicvein/cisco_ios_check_cpu_memory.json), [YAML](ansible/cisco_ios_check_cpu_memory.yml) | Cisco IOS | Check CPU and memory use (Cisco IOS / IOS-XE) |
| cisco_ios_check_environment | [Playbook](logicvein/cisco_ios_check_environment.json), [YAML](ansible/cisco_ios_check_environment.yml) | Cisco IOS | Check fans, power supplies and temperature (Cisco IOS / IOS-XE) |
| cisco_ios_check_hardening_baseline | [Playbook](logicvein/cisco_ios_check_hardening_baseline.json), [YAML](ansible/cisco_ios_check_hardening_baseline.yml) | Cisco IOS | Check the device against a hardening baseline (Cisco IOS / IOS-XE) |
| cisco_ios_check_interface_descriptions | [Playbook](logicvein/cisco_ios_check_interface_descriptions.json), [YAML](ansible/cisco_ios_check_interface_descriptions.yml) | Cisco IOS | Check that interfaces have descriptions (Cisco IOS / IOS-XE) |
| cisco_ios_check_local_user_secrets | [Playbook](logicvein/cisco_ios_check_local_user_secrets.json), [YAML](ansible/cisco_ios_check_local_user_secrets.yml) | Cisco IOS | Check how local user passwords are stored (Cisco IOS / IOS-XE) |
| cisco_ios_check_logging_config | [Playbook](logicvein/cisco_ios_check_logging_config.json), [YAML](ansible/cisco_ios_check_logging_config.yml) | Cisco IOS | Check the logging configuration (Cisco IOS / IOS-XE) |
| cisco_ios_check_ntp_servers | [Playbook](logicvein/cisco_ios_check_ntp_servers.json), [YAML](ansible/cisco_ios_check_ntp_servers.yml) | Cisco IOS | Check the NTP servers and clock (Cisco IOS / IOS-XE) |
| cisco_ios_check_snmp_security | [Playbook](logicvein/cisco_ios_check_snmp_security.json), [YAML](ansible/cisco_ios_check_snmp_security.yml) | Cisco IOS | Check SNMP community security (Cisco IOS / IOS-XE) |
| cisco_ios_check_stack_health | [Playbook](logicvein/cisco_ios_check_stack_health.json), [YAML](ansible/cisco_ios_check_stack_health.yml) | Cisco IOS | Check a switch stack's members (Cisco Catalyst) |
| cisco_ios_check_transceiver_levels | [Playbook](logicvein/cisco_ios_check_transceiver_levels.json), [YAML](ansible/cisco_ios_check_transceiver_levels.yml) | Cisco IOS | Check optical transceiver light levels (Cisco IOS / IOS-XE) |
| cisco_ios_check_unsaved_changes | [Playbook](logicvein/cisco_ios_check_unsaved_changes.json), [YAML](ansible/cisco_ios_check_unsaved_changes.yml) | Cisco IOS | Check for unsaved configuration changes (Cisco IOS / IOS-XE) |
| cisco_ios_check_unused_ports_shutdown | [Playbook](logicvein/cisco_ios_check_unused_ports_shutdown.json), [YAML](ansible/cisco_ios_check_unused_ports_shutdown.yml) | Cisco IOS | Check that unconnected ports are shut down (Cisco IOS / IOS-XE) |
| cisco_ios_check_vty_security | [Playbook](logicvein/cisco_ios_check_vty_security.json), [YAML](ansible/cisco_ios_check_vty_security.yml) | Cisco IOS | Check the VTY lines' security (Cisco IOS / IOS-XE) |
| cisco_ios_vpn_tunnel_status | [Playbook](logicvein/cisco_ios_vpn_tunnel_status.json), [YAML](ansible/cisco_ios_vpn_tunnel_status.yml) | Cisco IOS | Report IPsec VPN tunnel status (Cisco IOS / IOS-XE) |
| eos_check_environment | [Playbook](logicvein/eos_check_environment.json), [YAML](ansible/eos_check_environment.yml) | EOS | Check temperature, cooling and power (Arista EOS) |
| eos_check_hardening | [Playbook](logicvein/eos_check_hardening.json), [YAML](ansible/eos_check_hardening.yml) | EOS | Check an Arista switch against a hardening baseline (Arista EOS) |
| eos_check_mlag_health | [Playbook](logicvein/eos_check_mlag_health.json), [YAML](ansible/eos_check_mlag_health.yml) | EOS | Check MLAG health (Arista EOS) |
| junos_check_alarms | [Playbook](logicvein/junos_check_alarms.json), [YAML](ansible/junos_check_alarms.yml) | Junos | Check for chassis and system alarms (Juniper Junos) |
| junos_check_hardening | [Playbook](logicvein/junos_check_hardening.json), [YAML](ansible/junos_check_hardening.yml) | Junos | Check a Junos device against a hardening baseline (Juniper Junos) |
| nxos_check_hardening | [Playbook](logicvein/nxos_check_hardening.json), [YAML](ansible/nxos_check_hardening.yml) | NX-OS | Check an NX-OS switch against a hardening baseline (Cisco NX-OS) |
| nxos_port_channel_check | [Playbook](logicvein/nxos_port_channel_check.json), [YAML](ansible/nxos_port_channel_check.yml) | NX-OS | Check port-channel members (Cisco NX-OS) |
| nxos_vpc_health_check | [Playbook](logicvein/nxos_vpc_health_check.json), [YAML](ansible/nxos_vpc_health_check.yml) | NX-OS | Check vPC health (Cisco NX-OS) |
| routeros_check_services | [Playbook](logicvein/routeros_check_services.json), [YAML](ansible/routeros_check_services.yml) | RouterOS | Check management services (MikroTik RouterOS) |

</details>

<details>
<summary><b>Configuration standards</b> (23)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| aruba_set_ntp_servers | [Playbook](logicvein/aruba_set_ntp_servers.json), [YAML](ansible/aruba_set_ntp_servers.yml) | Aruba Controller | Set the NTP servers (Aruba wireless controller) |
| arubaoss_set_ntp | [Playbook](logicvein/arubaoss_set_ntp.json), [YAML](ansible/arubaoss_set_ntp.yml) | ArubaOS-Switch | Set the NTP servers (ArubaOS-Switch / HP ProCurve, 16.x) |
| bigip_set_ntp_servers | [Playbook](logicvein/bigip_set_ntp_servers.json), [YAML](ansible/bigip_set_ntp_servers.yml) | F5 BIG-IP | Set the NTP servers (F5 BIG-IP) |
| cisco_ios_add_logging_host | [Playbook](logicvein/cisco_ios_add_logging_host.json), [YAML](ansible/cisco_ios_add_logging_host.yml) | Cisco IOS | Add a missing syslog host (Cisco IOS / IOS-XE) |
| cisco_ios_add_ntp_server | [Playbook](logicvein/cisco_ios_add_ntp_server.json), [YAML](ansible/cisco_ios_add_ntp_server.yml) | Cisco IOS | Add a missing NTP server (Cisco IOS / IOS-XE) |
| cisco_ios_set_dns | [Playbook](logicvein/cisco_ios_set_dns.json), [YAML](ansible/cisco_ios_set_dns.yml) | Cisco IOS | Set the domain name and DNS servers (Cisco IOS / IOS-XE) |
| cisco_ios_set_hostname | [Playbook](logicvein/cisco_ios_set_hostname.json), [YAML](ansible/cisco_ios_set_hostname.yml) | Cisco IOS | Set the hostname (Cisco IOS / IOS-XE) |
| cisco_ios_set_logging_hosts | [Playbook](logicvein/cisco_ios_set_logging_hosts.json), [YAML](ansible/cisco_ios_set_logging_hosts.yml) | Cisco IOS | Set the syslog hosts and levels (Cisco IOS / IOS-XE) |
| cisco_ios_set_motd_banner | [Playbook](logicvein/cisco_ios_set_motd_banner.json), [YAML](ansible/cisco_ios_set_motd_banner.yml) | Cisco IOS | Set the MOTD banner (Cisco IOS / IOS-XE) |
| cisco_ios_set_ntp_servers | [Playbook](logicvein/cisco_ios_set_ntp_servers.json), [YAML](ansible/cisco_ios_set_ntp_servers.yml) | Cisco IOS | Make the NTP servers exactly a given list (Cisco IOS / IOS-XE) |
| cisco_ios_set_site_banner | [Playbook](logicvein/cisco_ios_set_site_banner.json), [YAML](ansible/cisco_ios_set_site_banner.yml) | Cisco IOS | Set a login banner built from site details (Cisco IOS / IOS-XE) |
| cisco_ios_set_snmp_location | [Playbook](logicvein/cisco_ios_set_snmp_location.json), [YAML](ansible/cisco_ios_set_snmp_location.yml) | Cisco IOS | Set the SNMP location (Cisco IOS / IOS-XE) |
| cisco_ios_set_timezone | [Playbook](logicvein/cisco_ios_set_timezone.json), [YAML](ansible/cisco_ios_set_timezone.yml) | Cisco IOS | Set the time zone and daylight saving (Cisco IOS / IOS-XE) |
| ciscosmb_set_ntp | [Playbook](logicvein/ciscosmb_set_ntp.json), [YAML](ansible/ciscosmb_set_ntp.yml) | Cisco SMB | Set the SNTP servers (Cisco Small Business: CBS, SG) |
| ciscosmb_set_syslog_host | [Playbook](logicvein/ciscosmb_set_syslog_host.json), [YAML](ansible/ciscosmb_set_syslog_host.yml) | Cisco SMB | Set the syslog server (Cisco Small Business: CBS, SG) |
| eos_set_ntp_servers | [Playbook](logicvein/eos_set_ntp_servers.json), [YAML](ansible/eos_set_ntp_servers.yml) | EOS | Make the NTP servers exactly a given list (Arista EOS) |
| exos_set_sntp | [Playbook](logicvein/exos_set_sntp.json), [YAML](ansible/exos_set_sntp.yml) | EXOS | Set the SNTP servers (Extreme Networks EXOS) |
| junos_set_ntp_servers | [Playbook](logicvein/junos_set_ntp_servers.json), [YAML](ansible/junos_set_ntp_servers.yml) | Junos | Make the NTP servers exactly a given list (Juniper Junos, NETCONF) |
| junos_set_syslog_host | [Playbook](logicvein/junos_set_syslog_host.json), [YAML](ansible/junos_set_syslog_host.yml) | Junos | Send syslog to a host (Juniper Junos, NETCONF) |
| nxos_set_ntp_servers | [Playbook](logicvein/nxos_set_ntp_servers.json), [YAML](ansible/nxos_set_ntp_servers.yml) | NX-OS | Make the NTP servers exactly a given list (Cisco NX-OS) |
| routeros_set_dns | [Playbook](logicvein/routeros_set_dns.json), [YAML](ansible/routeros_set_dns.yml) | RouterOS | Set the DNS servers (MikroTik RouterOS) |
| routeros_set_ntp | [Playbook](logicvein/routeros_set_ntp.json), [YAML](ansible/routeros_set_ntp.yml) | RouterOS | Set the NTP client servers (MikroTik RouterOS 7) |
| voss_set_ntp | [Playbook](logicvein/voss_set_ntp.json), [YAML](ansible/voss_set_ntp.yml) | VOSS | Set the NTP servers (Extreme Networks VOSS / Fabric Engine) |

</details>

<details>
<summary><b>Access and security</b> (19)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| arubaoss_check_management_security | [Playbook](logicvein/arubaoss_check_management_security.json), [YAML](ansible/arubaoss_check_management_security.yml) | ArubaOS-Switch | Check management access settings (ArubaOS-Switch / HP ProCurve) |
| arubaoss_disable_insecure_services | [Playbook](logicvein/arubaoss_disable_insecure_services.json), [YAML](ansible/arubaoss_disable_insecure_services.yml) | ArubaOS-Switch | Turn off telnet and the plain-HTTP web interface (ArubaOS-Switch / HP ProCurve) |
| asa_add_object_group_hosts | [Playbook](logicvein/asa_add_object_group_hosts.json), [YAML](ansible/asa_add_object_group_hosts.yml) | ASA | Add hosts to a network object-group (Cisco ASA) |
| bigip_change_user_password | [Playbook](logicvein/bigip_change_user_password.json), [YAML](ansible/bigip_change_user_password.yml) | F5 BIG-IP | Change a local user's password (F5 BIG-IP) |
| cisco_ios_add_acl_entries | [Playbook](logicvein/cisco_ios_add_acl_entries.json), [YAML](ansible/cisco_ios_add_acl_entries.yml) | Cisco IOS | Add entries to a named extended ACL (Cisco IOS / IOS-XE) |
| cisco_ios_apply_hardening_baseline | [Playbook](logicvein/cisco_ios_apply_hardening_baseline.json), [YAML](ansible/cisco_ios_apply_hardening_baseline.yml) | Cisco IOS | Apply common hardening settings (Cisco IOS / IOS-XE) |
| cisco_ios_fix_snmp_acl | [Playbook](logicvein/cisco_ios_fix_snmp_acl.json), [YAML](ansible/cisco_ios_fix_snmp_acl.yml) | Cisco IOS | Make the SNMP ACL match the approved list (Cisco IOS / IOS-XE) |
| cisco_ios_generate_ssh_rsa_key | [Playbook](logicvein/cisco_ios_generate_ssh_rsa_key.json), [YAML](ansible/cisco_ios_generate_ssh_rsa_key.yml) | Cisco IOS | Generate the SSH RSA key (Cisco IOS / IOS-XE) |
| cisco_ios_harden_ssh | [Playbook](logicvein/cisco_ios_harden_ssh.json), [YAML](ansible/cisco_ios_harden_ssh.yml) | Cisco IOS | Harden SSH and login (Cisco IOS / IOS-XE) |
| cisco_ios_remove_snmp_communities | [Playbook](logicvein/cisco_ios_remove_snmp_communities.json), [YAML](ansible/cisco_ios_remove_snmp_communities.yml) | Cisco IOS | Remove SNMP communities by name (Cisco IOS / IOS-XE) |
| cisco_ios_remove_unapproved_users | [Playbook](logicvein/cisco_ios_remove_unapproved_users.json), [YAML](ansible/cisco_ios_remove_unapproved_users.yml) | Cisco IOS | Remove local users that aren't approved (Cisco IOS / IOS-XE) |
| cisco_ios_vty_exec_timeout | [Playbook](logicvein/cisco_ios_vty_exec_timeout.json), [YAML](ansible/cisco_ios_vty_exec_timeout.yml) | Cisco IOS | Set the idle session timeout on the VTY lines (Cisco IOS / IOS-XE) |
| cisco_ios_vty_ssh_only | [Playbook](logicvein/cisco_ios_vty_ssh_only.json), [YAML](ansible/cisco_ios_vty_ssh_only.yml) | Cisco IOS | Allow only SSH on the VTY lines (Cisco IOS / IOS-XE) |
| ciscosmb_check_management_security | [Playbook](logicvein/ciscosmb_check_management_security.json), [YAML](ansible/ciscosmb_check_management_security.yml) | Cisco SMB | Check management access settings (Cisco Small Business: CBS, SG) |
| exos_check_management_security | [Playbook](logicvein/exos_check_management_security.json), [YAML](ansible/exos_check_management_security.yml) | EXOS | Check management access settings (Extreme Networks EXOS) |
| nxos_disable_bash_scp | [Playbook](logicvein/nxos_disable_bash_scp.json), [YAML](ansible/nxos_disable_bash_scp.yml) | NX-OS | Turn off the Bash shell and SCP server features (Cisco NX-OS) |
| routeros_address_list_add | [Playbook](logicvein/routeros_address_list_add.json), [YAML](ansible/routeros_address_list_add.yml) | RouterOS | Add an address to a firewall address list (MikroTik RouterOS) |
| routeros_disable_insecure_services | [Playbook](logicvein/routeros_disable_insecure_services.json), [YAML](ansible/routeros_disable_insecure_services.yml) | RouterOS | Turn off insecure management services (MikroTik RouterOS) |
| voss_check_management_security | [Playbook](logicvein/voss_check_management_security.json), [YAML](ansible/voss_check_management_security.yml) | VOSS | Check management access settings (Extreme Networks VOSS / Fabric Engine) |

</details>

<details>
<summary><b>Switching and interfaces</b> (38)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| arubaoss_configure_vlan | [Playbook](logicvein/arubaoss_configure_vlan.json), [YAML](ansible/arubaoss_configure_vlan.yml) | ArubaOS-Switch | Create or update a VLAN and its ports (ArubaOS-Switch / HP ProCurve) |
| arubaoss_port_status_report | [Playbook](logicvein/arubaoss_port_status_report.json), [YAML](ansible/arubaoss_port_status_report.yml) | ArubaOS-Switch | Report port status (ArubaOS-Switch / HP ProCurve) |
| arubaoss_vlan_report | [Playbook](logicvein/arubaoss_vlan_report.json), [YAML](ansible/arubaoss_vlan_report.yml) | ArubaOS-Switch | Report the VLANs and their ports (ArubaOS-Switch / HP ProCurve) |
| cisco_ios_access_port_disable | [Playbook](logicvein/cisco_ios_access_port_disable.json), [YAML](ansible/cisco_ios_access_port_disable.yml) | Cisco IOS | Disable an access port (Cisco IOS / IOS-XE) |
| cisco_ios_access_port_enable | [Playbook](logicvein/cisco_ios_access_port_enable.json), [YAML](ansible/cisco_ios_access_port_enable.yml) | Cisco IOS | Enable an access port (Cisco IOS / IOS-XE) |
| cisco_ios_access_port_set_vlan | [Playbook](logicvein/cisco_ios_access_port_set_vlan.json), [YAML](ansible/cisco_ios_access_port_set_vlan.yml) | Cisco IOS | Assign a VLAN to an access port (Cisco IOS / IOS-XE) |
| cisco_ios_bounce_interface | [Playbook](logicvein/cisco_ios_bounce_interface.json), [YAML](ansible/cisco_ios_bounce_interface.yml) | Cisco IOS | Bounce an interface: shut it down and bring it back up (Cisco IOS / IOS-XE) |
| cisco_ios_clear_port_security | [Playbook](logicvein/cisco_ios_clear_port_security.json), [YAML](ansible/cisco_ios_clear_port_security.yml) | Cisco IOS | Clear port security on a port (Cisco IOS / IOS-XE) |
| cisco_ios_configure_access_port | [Playbook](logicvein/cisco_ios_configure_access_port.json), [YAML](ansible/cisco_ios_configure_access_port.yml) | Cisco IOS | Configure an access port from a standard template (Cisco IOS / IOS-XE) |
| cisco_ios_configure_storm_control | [Playbook](logicvein/cisco_ios_configure_storm_control.json), [YAML](ansible/cisco_ios_configure_storm_control.yml) | Cisco IOS | Configure storm control on access ports (Cisco IOS / IOS-XE) |
| cisco_ios_configure_trunk_port | [Playbook](logicvein/cisco_ios_configure_trunk_port.json), [YAML](ansible/cisco_ios_configure_trunk_port.yml) | Cisco IOS | Configure a trunk port (Cisco IOS / IOS-XE) |
| cisco_ios_create_svi | [Playbook](logicvein/cisco_ios_create_svi.json), [YAML](ansible/cisco_ios_create_svi.yml) | Cisco IOS | Create a VLAN interface (SVI) (Cisco IOS / IOS-XE) |
| cisco_ios_create_vlans | [Playbook](logicvein/cisco_ios_create_vlans.json), [YAML](ansible/cisco_ios_create_vlans.yml) | Cisco IOS | Create VLANs (Cisco IOS / IOS-XE) |
| cisco_ios_delete_vlans | [Playbook](logicvein/cisco_ios_delete_vlans.json), [YAML](ansible/cisco_ios_delete_vlans.yml) | Cisco IOS | Delete VLANs (Cisco IOS / IOS-XE) |
| cisco_ios_enable_portfast_bpduguard | [Playbook](logicvein/cisco_ios_enable_portfast_bpduguard.json), [YAML](ansible/cisco_ios_enable_portfast_bpduguard.yml) | Cisco IOS | Turn on PortFast and BPDU Guard on access ports (Cisco IOS / IOS-XE) |
| cisco_ios_errdisable_recovery | [Playbook](logicvein/cisco_ios_errdisable_recovery.json), [YAML](ansible/cisco_ios_errdisable_recovery.yml) | Cisco IOS | Turn on automatic err-disable recovery (Cisco IOS / IOS-XE) |
| cisco_ios_poe_power_cycle | [Playbook](logicvein/cisco_ios_poe_power_cycle.json), [YAML](ansible/cisco_ios_poe_power_cycle.yml) | Cisco IOS | Power-cycle a PoE device (Cisco IOS / IOS-XE) |
| cisco_ios_port_status_report | [Playbook](logicvein/cisco_ios_port_status_report.json), [YAML](ansible/cisco_ios_port_status_report.yml) | Cisco IOS | Report port status (Cisco IOS / IOS-XE) |
| cisco_ios_recover_down_interface | [Playbook](logicvein/cisco_ios_recover_down_interface.json), [YAML](ansible/cisco_ios_recover_down_interface.yml) | Cisco IOS | Bring a down interface back up (Cisco IOS / IOS-XE) |
| cisco_ios_recover_err_disabled_ports | [Playbook](logicvein/cisco_ios_recover_err_disabled_ports.json), [YAML](ansible/cisco_ios_recover_err_disabled_ports.yml) | Cisco IOS | Recover err-disabled ports (Cisco IOS / IOS-XE) |
| cisco_ios_set_dhcp_helpers | [Playbook](logicvein/cisco_ios_set_dhcp_helpers.json), [YAML](ansible/cisco_ios_set_dhcp_helpers.yml) | Cisco IOS | Set the DHCP relay addresses on an interface (Cisco IOS / IOS-XE) |
| cisco_ios_set_interface_description | [Playbook](logicvein/cisco_ios_set_interface_description.json), [YAML](ansible/cisco_ios_set_interface_description.yml) | Cisco IOS | Set an interface description (Cisco IOS / IOS-XE) |
| cisco_ios_shutdown_interface | [Playbook](logicvein/cisco_ios_shutdown_interface.json), [YAML](ansible/cisco_ios_shutdown_interface.yml) | Cisco IOS | Shut an interface down and keep it down (Cisco IOS / IOS-XE) |
| cisco_ios_shutdown_unused_ports | [Playbook](logicvein/cisco_ios_shutdown_unused_ports.json), [YAML](ansible/cisco_ios_shutdown_unused_ports.yml) | Cisco IOS | Shut down unused switch ports (Cisco IOS / IOS-XE) |
| cisco_ios_trunk_add_vlans | [Playbook](logicvein/cisco_ios_trunk_add_vlans.json), [YAML](ansible/cisco_ios_trunk_add_vlans.yml) | Cisco IOS | Add VLANs to a trunk port (Cisco IOS / IOS-XE) |
| cisco_ios_trunk_remove_vlans | [Playbook](logicvein/cisco_ios_trunk_remove_vlans.json), [YAML](ansible/cisco_ios_trunk_remove_vlans.yml) | Cisco IOS | Remove VLANs from a trunk port (Cisco IOS / IOS-XE) |
| ciscosmb_access_port_vlan | [Playbook](logicvein/ciscosmb_access_port_vlan.json), [YAML](ansible/ciscosmb_access_port_vlan.yml) | Cisco SMB | Put an access port in a VLAN (Cisco Small Business: CBS, SG) |
| ciscosmb_port_status_report | [Playbook](logicvein/ciscosmb_port_status_report.json), [YAML](ansible/ciscosmb_port_status_report.yml) | Cisco SMB | Report port status (Cisco Small Business: CBS, SG) |
| eos_configure_access_port | [Playbook](logicvein/eos_configure_access_port.json), [YAML](ansible/eos_configure_access_port.yml) | EOS | Configure an access port (Arista EOS) |
| eos_create_vlans | [Playbook](logicvein/eos_create_vlans.json), [YAML](ansible/eos_create_vlans.yml) | EOS | Create VLANs (Arista EOS) |
| exos_create_vlan | [Playbook](logicvein/exos_create_vlan.json), [YAML](ansible/exos_create_vlan.yml) | EXOS | Create a VLAN and add ports (Extreme Networks EXOS) |
| exos_port_status_report | [Playbook](logicvein/exos_port_status_report.json), [YAML](ansible/exos_port_status_report.yml) | EXOS | Report port status (Extreme Networks EXOS) |
| exos_set_port_state | [Playbook](logicvein/exos_set_port_state.json), [YAML](ansible/exos_set_port_state.yml) | EXOS | Enable or disable a port, and label it (Extreme Networks EXOS) |
| junos_set_interface_description | [Playbook](logicvein/junos_set_interface_description.json), [YAML](ansible/junos_set_interface_description.yml) | Junos | Set an interface description (Juniper Junos, NETCONF) |
| nxos_configure_access_port | [Playbook](logicvein/nxos_configure_access_port.json), [YAML](ansible/nxos_configure_access_port.yml) | NX-OS | Configure an access port (Cisco NX-OS) |
| nxos_create_vlans | [Playbook](logicvein/nxos_create_vlans.json), [YAML](ansible/nxos_create_vlans.yml) | NX-OS | Create VLANs (Cisco NX-OS) |
| voss_create_vlan | [Playbook](logicvein/voss_create_vlan.json), [YAML](ansible/voss_create_vlan.yml) | VOSS | Create a VLAN and add ports (Extreme Networks VOSS / Fabric Engine) |
| voss_port_status_report | [Playbook](logicvein/voss_port_status_report.json), [YAML](ansible/voss_port_status_report.yml) | VOSS | Report port status (Extreme Networks VOSS / Fabric Engine) |

</details>

<details>
<summary><b>Routing</b> (13)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| multi_route_lookup | [Playbook](logicvein/multi_route_lookup.json), [YAML](ansible/multi_route_lookup.yml) | Multi-vendor | Look up the route to a destination (any supported platform) |
| cisco_ios_add_static_route | [Playbook](logicvein/cisco_ios_add_static_route.json), [YAML](ansible/cisco_ios_add_static_route.yml) | Cisco IOS | Add a static route if it's missing (Cisco IOS / IOS-XE) |
| cisco_ios_bgp_neighbor_shutdown | [Playbook](logicvein/cisco_ios_bgp_neighbor_shutdown.json), [YAML](ansible/cisco_ios_bgp_neighbor_shutdown.yml) | Cisco IOS | Shut down or re-enable a BGP neighbor (Cisco IOS / IOS-XE) |
| cisco_ios_check_bgp_neighbors | [Playbook](logicvein/cisco_ios_check_bgp_neighbors.json), [YAML](ansible/cisco_ios_check_bgp_neighbors.yml) | Cisco IOS | Check that BGP sessions are established (Cisco IOS / IOS-XE) |
| cisco_ios_check_ospf_flood_pacing | [Playbook](logicvein/cisco_ios_check_ospf_flood_pacing.json), [YAML](ansible/cisco_ios_check_ospf_flood_pacing.yml) | Cisco IOS | Check the OSPF flood pacing timer (Cisco IOS / IOS-XE) |
| cisco_ios_check_ospf_neighbors | [Playbook](logicvein/cisco_ios_check_ospf_neighbors.json), [YAML](ansible/cisco_ios_check_ospf_neighbors.yml) | Cisco IOS | Check OSPF adjacencies (Cisco IOS / IOS-XE) |
| cisco_ios_disable_proxy_arp | [Playbook](logicvein/cisco_ios_disable_proxy_arp.json), [YAML](ansible/cisco_ios_disable_proxy_arp.yml) | Cisco IOS | Turn off proxy ARP on routed interfaces (Cisco IOS / IOS-XE) |
| cisco_ios_hsrp_set_priority | [Playbook](logicvein/cisco_ios_hsrp_set_priority.json), [YAML](ansible/cisco_ios_hsrp_set_priority.yml) | Cisco IOS | Change an HSRP group's priority (Cisco IOS / IOS-XE) |
| cisco_ios_ospf_max_metric | [Playbook](logicvein/cisco_ios_ospf_max_metric.json), [YAML](ansible/cisco_ios_ospf_max_metric.yml) | Cisco IOS | Drain or restore OSPF traffic through this router (Cisco IOS / IOS-XE) |
| eos_check_bgp_neighbors | [Playbook](logicvein/eos_check_bgp_neighbors.json), [YAML](ansible/eos_check_bgp_neighbors.yml) | EOS | Check that BGP sessions are established (Arista EOS) |
| junos_check_bgp_neighbors | [Playbook](logicvein/junos_check_bgp_neighbors.json), [YAML](ansible/junos_check_bgp_neighbors.yml) | Junos | Check that BGP sessions are established (Juniper Junos) |
| junos_check_ospf_neighbors | [Playbook](logicvein/junos_check_ospf_neighbors.json), [YAML](ansible/junos_check_ospf_neighbors.yml) | Junos | Check OSPF adjacencies (Juniper Junos) |
| nxos_check_bgp_neighbors | [Playbook](logicvein/nxos_check_bgp_neighbors.json), [YAML](ansible/nxos_check_bgp_neighbors.yml) | NX-OS | Check that BGP sessions are established (Cisco NX-OS) |

</details>

<details>
<summary><b>Load balancing</b> (3)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| bigip_pool_health_check | [Playbook](logicvein/bigip_pool_health_check.json), [YAML](ansible/bigip_pool_health_check.yml) | F5 BIG-IP | Check that every LTM pool is up (F5 BIG-IP) |
| bigip_pool_member_state | [Playbook](logicvein/bigip_pool_member_state.json), [YAML](ansible/bigip_pool_member_state.yml) | F5 BIG-IP | Enable, disable or force offline a pool member (F5 BIG-IP) |
| bigip_virtual_server_report | [Playbook](logicvein/bigip_virtual_server_report.json), [YAML](ansible/bigip_virtual_server_report.yml) | F5 BIG-IP | Report the virtual servers and their state (F5 BIG-IP) |

</details>

<details>
<summary><b>Troubleshooting</b> (10)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| multi_config_search | [Playbook](logicvein/multi_config_search.json), [YAML](ansible/multi_config_search.yml) | Multi-vendor | Search the running configuration (any supported platform) |
| multi_run_show_commands | [Playbook](logicvein/multi_run_show_commands.json), [YAML](ansible/multi_run_show_commands.yml) | Multi-vendor | Run show commands and return their output (any supported platform) |
| asa_packet_tracer | [Playbook](logicvein/asa_packet_tracer.json), [YAML](ansible/asa_packet_tracer.yml) | ASA | Trace a packet through the firewall (Cisco ASA) |
| cisco_ios_arp_lookup | [Playbook](logicvein/cisco_ios_arp_lookup.json), [YAML](ansible/cisco_ios_arp_lookup.yml) | Cisco IOS | Look up an ARP entry (Cisco IOS / IOS-XE) |
| cisco_ios_clear_interface_counters | [Playbook](logicvein/cisco_ios_clear_interface_counters.json), [YAML](ansible/cisco_ios_clear_interface_counters.yml) | Cisco IOS | Clear interface counters (Cisco IOS / IOS-XE) |
| cisco_ios_find_mac_address | [Playbook](logicvein/cisco_ios_find_mac_address.json), [YAML](ansible/cisco_ios_find_mac_address.yml) | Cisco IOS | Find which port a MAC address is on (Cisco IOS / IOS-XE) |
| cisco_ios_logging_search | [Playbook](logicvein/cisco_ios_logging_search.json), [YAML](ansible/cisco_ios_logging_search.yml) | Cisco IOS | Search the log buffer (Cisco IOS / IOS-XE) |
| cisco_ios_show_matching_interfaces | [Playbook](logicvein/cisco_ios_show_matching_interfaces.json), [YAML](ansible/cisco_ios_show_matching_interfaces.yml) | Cisco IOS | Show the interfaces that have given IP addresses (Cisco IOS / IOS-XE) |
| cisco_ios_troubleshooting_snapshot | [Playbook](logicvein/cisco_ios_troubleshooting_snapshot.json), [YAML](ansible/cisco_ios_troubleshooting_snapshot.yml) | Cisco IOS | Collect a troubleshooting snapshot (Cisco IOS / IOS-XE) |
| junos_last_commit_diff | [Playbook](logicvein/junos_last_commit_diff.json), [YAML](ansible/junos_last_commit_diff.yml) | Junos | Show what the last commits changed (Juniper Junos) |

</details>

<details>
<summary><b>Backups, saving and rollback</b> (13)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| multi_save_config | [Playbook](logicvein/multi_save_config.json), [YAML](ansible/multi_save_config.yml) | Multi-vendor | Save the running configuration (any supported platform except F5) |
| asa_save_config | [Playbook](logicvein/asa_save_config.json), [YAML](ansible/asa_save_config.yml) | ASA | Save the running configuration (Cisco ASA) |
| bigip_config_sync | [Playbook](logicvein/bigip_config_sync.json), [YAML](ansible/bigip_config_sync.yml) | F5 BIG-IP | Sync the configuration to the device group (F5 BIG-IP) |
| bigip_save_config | [Playbook](logicvein/bigip_save_config.json), [YAML](ansible/bigip_save_config.yml) | F5 BIG-IP | Save the running configuration (F5 BIG-IP) |
| cisco_ios_backup_config_to_flash | [Playbook](logicvein/cisco_ios_backup_config_to_flash.json), [YAML](ansible/cisco_ios_backup_config_to_flash.yml) | Cisco IOS | Copy the running configuration to flash (Cisco IOS / IOS-XE) |
| cisco_ios_configure_archive | [Playbook](logicvein/cisco_ios_configure_archive.json), [YAML](ansible/cisco_ios_configure_archive.yml) | Cisco IOS | Turn on configuration archiving (Cisco IOS / IOS-XE) |
| cisco_ios_save_config | [Playbook](logicvein/cisco_ios_save_config.json), [YAML](ansible/cisco_ios_save_config.yml) | Cisco IOS | Save the running configuration if it has unsaved changes (Cisco IOS / IOS-XE) |
| eos_save_config | [Playbook](logicvein/eos_save_config.json), [YAML](ansible/eos_save_config.yml) | EOS | Save the running configuration if it has unsaved changes (Arista EOS) |
| junos_commit_confirmed | [Playbook](logicvein/junos_commit_confirmed.json), [YAML](ansible/junos_commit_confirmed.yml) | Junos | Apply set commands with an automatic rollback (Juniper Junos, NETCONF) |
| junos_confirm_commit | [Playbook](logicvein/junos_confirm_commit.json), [YAML](ansible/junos_confirm_commit.yml) | Junos | Confirm a pending commit confirmed (Juniper Junos, NETCONF) |
| nxos_checkpoint_create | [Playbook](logicvein/nxos_checkpoint_create.json), [YAML](ansible/nxos_checkpoint_create.yml) | NX-OS | Create a configuration checkpoint (Cisco NX-OS) |
| nxos_checkpoint_rollback | [Playbook](logicvein/nxos_checkpoint_rollback.json), [YAML](ansible/nxos_checkpoint_rollback.yml) | NX-OS | Roll back to a configuration checkpoint (Cisco NX-OS) |
| nxos_save_config | [Playbook](logicvein/nxos_save_config.json), [YAML](ansible/nxos_save_config.yml) | NX-OS | Save the running configuration if it has unsaved changes (Cisco NX-OS) |

</details>

<details>
<summary><b>OS upgrades</b> (19)</summary>

| Name | Files | Platform | What it does |
|---|---|---|---|
| aruba_set_boot_partition | [Playbook](logicvein/aruba_set_boot_partition.json), [YAML](ansible/aruba_set_boot_partition.yml) | Aruba Controller | Boot the partition holding an ArubaOS version (Aruba wireless controller) |
| aruba_upgrade_precheck | [Playbook](logicvein/aruba_upgrade_precheck.json), [YAML](ansible/aruba_upgrade_precheck.yml) | Aruba Controller | Check an ArubaOS upgrade is ready (Aruba wireless controller) |
| cisco_ios_cancel_scheduled_reload | [Playbook](logicvein/cisco_ios_cancel_scheduled_reload.json), [YAML](ansible/cisco_ios_cancel_scheduled_reload.yml) | Cisco IOS | Cancel a scheduled reload (Cisco IOS / IOS-XE) |
| cisco_ios_install_remove_inactive | [Playbook](logicvein/cisco_ios_install_remove_inactive.json), [YAML](ansible/cisco_ios_install_remove_inactive.yml) | Cisco IOS | Remove inactive install packages from flash (Cisco IOS-XE, INSTALL mode) |
| cisco_ios_make_flash_room | [Playbook](logicvein/cisco_ios_make_flash_room.json), [YAML](ansible/cisco_ios_make_flash_room.yml) | Cisco IOS | Make room in flash for a new image (Cisco IOS) |
| cisco_ios_schedule_reload | [Playbook](logicvein/cisco_ios_schedule_reload.json), [YAML](ansible/cisco_ios_schedule_reload.yml) | Cisco IOS | Schedule a reload (Cisco IOS / IOS-XE) |
| cisco_ios_set_boot_image | [Playbook](logicvein/cisco_ios_set_boot_image.json), [YAML](ansible/cisco_ios_set_boot_image.yml) | Cisco IOS | Set the boot image (Cisco IOS, bundle mode) |
| cisco_ios_upgrade_precheck | [Playbook](logicvein/cisco_ios_upgrade_precheck.json), [YAML](ansible/cisco_ios_upgrade_precheck.yml) | Cisco IOS | Check a switch is ready for an IOS upgrade (Cisco IOS, bundle mode) |
| cisco_ios_verify_image_md5 | [Playbook](logicvein/cisco_ios_verify_image_md5.json), [YAML](ansible/cisco_ios_verify_image_md5.yml) | Cisco IOS | Verify an OS image's MD5 checksum (Cisco IOS / IOS-XE) |
| cisco_ios_verify_version | [Playbook](logicvein/cisco_ios_verify_version.json), [YAML](ansible/cisco_ios_verify_version.yml) | Cisco IOS | Check the device runs the expected version (Cisco IOS / IOS-XE) |
| cisco_ios_xe_install_image | [Playbook](logicvein/cisco_ios_xe_install_image.json), [YAML](ansible/cisco_ios_xe_install_image.yml) | Cisco IOS | Install and activate a new image (Cisco IOS-XE, INSTALL mode) |
| cisco_ios_xe_upgrade_precheck | [Playbook](logicvein/cisco_ios_xe_upgrade_precheck.json), [YAML](ansible/cisco_ios_xe_upgrade_precheck.yml) | Cisco IOS | Check a Catalyst switch is ready for an IOS-XE upgrade (Cisco IOS-XE) |
| junos_storage_cleanup | [Playbook](logicvein/junos_storage_cleanup.json), [YAML](ansible/junos_storage_cleanup.yml) | Junos | Free up storage (Juniper Junos) |
| junos_upgrade_precheck | [Playbook](logicvein/junos_upgrade_precheck.json), [YAML](ansible/junos_upgrade_precheck.yml) | Junos | Check a Junos device is ready for an upgrade (Juniper Junos) |
| nxos_reload | [Playbook](logicvein/nxos_reload.json), [YAML](ansible/nxos_reload.yml) | NX-OS | Reload into a new boot image (Cisco NX-OS) |
| nxos_set_boot_image | [Playbook](logicvein/nxos_set_boot_image.json), [YAML](ansible/nxos_set_boot_image.yml) | NX-OS | Set the NX-OS boot image (Cisco NX-OS) |
| nxos_upgrade_precheck | [Playbook](logicvein/nxos_upgrade_precheck.json), [YAML](ansible/nxos_upgrade_precheck.yml) | NX-OS | Check a Nexus switch is ready for an NX-OS upgrade (Cisco NX-OS) |
| nxos_verify_image_md5 | [Playbook](logicvein/nxos_verify_image_md5.json), [YAML](ansible/nxos_verify_image_md5.yml) | NX-OS | Verify an OS image's MD5 checksum (Cisco NX-OS) |
| nxos_verify_version | [Playbook](logicvein/nxos_verify_version.json), [YAML](ansible/nxos_verify_version.yml) | NX-OS | Check the switch runs the expected version (Cisco NX-OS) |

</details>
