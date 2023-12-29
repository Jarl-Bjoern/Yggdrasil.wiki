<a name="overview"></a>
UNDER CONSTRUCTION
| Category | Name |
| --- | --- |
| `Main Category` | - complete |
| | - custom |
| | - forensic |
| | - pentest |
| | - hardening |
| | - training |
| | - red_teaming |
| | - development |
| | |
| `Second Category ` | |
| | |
| `Hardening` | |
| | |
| `Custom Configuration` | |
| | |
<br /><br />

<a name="automated_install"></a>
If you are already familiar with the program, then you can also run it completely automatically using the `cat <<EOF` command.

```bash
# Automated Variant text based without Hardening
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py -sH
pentest
infrastructure
full
complete
homesen
homesen
cronjob
EOF

# Automated Variant without Hardening with numbers
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py -sH
4
1
1
1
1
1
1
EOF

# Automated Variant with multiple pentesting categories without Hardening with numbers
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py -sH
4
1,5
1
1
1
1
EOF
```

<br /><strong>Notice:</strong> Make sure that if you use the Complete installation from Hardening part, that you also specify the IP address for the SSH server, otherwise you will end up in an exception.

```bash
# Automated Variant with multiple pentesting categories text based
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py
pentest
infrastructure,web
complete
192.168.2.1
complete
homesen
homesen
cronjob
EOF

# Automated Variant with multiple pentesting categories with numbers
cat <<EOF | sudo python3 /opt/Yggdrasil/yggdrasil.py
4
1,5
1
192.168.2.1
1
1
1
1
EOF
```

<br />