# Ohalo Data X-Ray 8.3.1 Single-VM AWS EC2 Runbook

This runbook covers installing Ohalo Data X-Ray 8.3.1 on a single AWS EC2 VM and integrating it with a Collibra instance that uses a self-signed TLS certificate.

Do not commit real passwords, tokens, private keys, or customer data to GitHub. Replace all placeholder values before running commands.

## 1. Architecture

- One AWS EC2 instance runs the complete Data X-Ray stack.
- Data X-Ray containers run as the Linux user `ohalo` using rootless Podman.
- Ansible is run locally from the EC2 host using `-c local`.
- Collibra is reachable over HTTPS, for example:

```text
https://<collibra-hostname>:4444
```

## 2. Prerequisites

- RHEL 8.9+, RHEL 8.10, Rocky Linux 8, or AlmaLinux 8.
- Recommended single-server sizing: about 48 vCPU and 128 GB RAM for production-like use.
- Fast SSD/NVMe-backed storage, with at least 1 TB for `/opt/xray`.
- Ohalo-provided GitHub artifact token.
- Ohalo-provided GHCR container registry credentials.
- A DNS name and TLS certificate for the Data X-Ray UI, or the generated self-signed DXR cert for testing.
- Network access:
  - DXR VM outbound to `ghcr.io` and GitHub API.
  - DXR VM outbound to the Collibra host and port.
  - Users inbound to DXR on `443`.

## 3. Prepare The EC2 Host

SSH to the EC2 instance:

```bash
sudo dnf update -y
sudo dnf install -y python3 tar gzip jq openssl git firewalld ansible-core
sudo systemctl enable --now firewalld

sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-dxr.conf
```

Mount the data disk to `/opt/xray` and persist it in `/etc/fstab`.

```bash
sudo mkdir -p /opt/xray
```

## 4. Download Ohalo Ansible Artifacts

Use the Ohalo-provided artifact token.

```bash
export GH_TOKEN='<ohalo-artifact-token>'
export DXR_VERSION='8.3.1'

curl -s -L -o "ohalo-ansible-${DXR_VERSION}.tar.gz" \
  -H "Accept: application/octet-stream" \
  -H "Authorization: Bearer ${GH_TOKEN}" \
  "$(curl -s -H "Authorization: Bearer ${GH_TOKEN}" \
    "https://api.github.com/repos/Ohalo-Ltd/artifacts/releases/tags/${DXR_VERSION}" \
    | python3 -c 'import json,sys; r=json.load(sys.stdin); print([i["url"] for i in r["assets"] if i["name"]=="ohalo-ansible.tar.gz"][0])')"

tar -xzf "ohalo-ansible-${DXR_VERSION}.tar.gz"
unset GH_TOKEN DXR_VERSION
```

Create an inventory from the single-server sample:

```bash
cp ohalo-ansible/inventory-example-dxr-single-server.json inventory.json
```

## 5. Configure `inventory.json`

The single-server inventory uses host variables under:

```json
{
  "ohalo": {
    "hosts": {
      "ohalo-single-server": {
      }
    }
  }
}
```

Add all settings inside the `ohalo.hosts.ohalo-single-server` object.

Minimum important fields:

```json
{
  "ansible_host": "127.0.0.1",
  "internal_ip": "<ec2-private-ip>",
  "server_url": "https://<dxr-hostname>",
  "dxr_version": "8.3.1",
  "ghcr_username": "<ohalo-ghcr-username>",
  "ghcr_token": "<ohalo-ghcr-token>",
  "xray_collibra_syncer_enabled": true,
  "jwt_hmac_secret": "<base64-secret>",
  "envelope_encryption_kek_current": "<base64-secret>",
  "xray_api_admin_user_password": "<admin-password>",
  "xray_api_system_user_password": "<system-password>"
}
```

Generate secrets:

```bash
openssl rand -base64 64   # jwt_hmac_secret
openssl rand -base64 32   # envelope_encryption_kek_current
```

Password policy for built-in users:

- 14 to 128 characters.
- At least one uppercase letter.
- At least one lowercase letter.
- At least one digit.
- At least one special character.
- No whitespace.
- Must not contain `admin`.
- No simple alphabetical, numerical, or keyboard sequences such as `abcd`, `1234`, or `qwer`.

Example shape only:

```json
"xray_api_admin_user_password": "Replace-Me-Strong7!"
```

## 6. Run The Install

When Ansible is running on the same EC2 instance, use local connection:

```bash
ansible-playbook -v \
  -i inventory.json \
  -c local \
  --become \
  ohalo-ansible/deploy-dxr-single-server-playbook.yml
```

If you receive an SSH error to `127.0.0.1`, you forgot `-c local`.

## 7. Validate DXR

Containers run under the `ohalo` user, not under root and not under the admin SSH user.

```bash
sudo -iu ohalo podman ps -a
sudo -iu ohalo podman images
```

Useful logs:

```bash
sudo tail -200 /var/log/ohalo/xray-api/xray-api.log
sudo tail -200 /var/log/ohalo/xray-collibra-syncer/xray-collibra-syncer.log
```

Default login:

```text
Username: admin
Password: value of xray_api_admin_user_password from inventory.json
```

Do not use `admin/admin`. If the account is locked due to failed attempts, wait for the lockout period or restart the API after confirming the correct password:

```bash
sudo -iu ohalo podman restart xray-api
```

## 8. Enable Collibra In DXR

In Data X-Ray, go to:

```text
Admin Center -> Actions -> Collibra
```

Use:

```text
Collibra instance URL: https://<collibra-hostname>:4444
Username: <collibra-service-account>
Password: <collibra-service-account-password>
Community name: DXR Community
Scope name: DXR Scope
Annotator catalog name: Annotator Catalog
```

Then save.

## 9. Trust A Self-Signed Collibra Certificate

First confirm the DXR VM can reach Collibra:

```bash
curl -kI https://<collibra-hostname>:4444
```

Expected result is an HTTP response, often `302` to a sign-in page. A timeout means the Collibra security group or network route is not open.

Create the certificate directory on the DXR host:

```bash
HOST='<collibra-hostname>'
PORT='4444'
CERT_DIR='/opt/xray/certs/ca_certificates'
CERT_FILE="${CERT_DIR}/${HOST}.crt"

sudo mkdir -p "$CERT_DIR"

openssl s_client -connect "${HOST}:${PORT}" -servername "$HOST" -showcerts </dev/null 2>/dev/null \
| sed -n '/-----BEGIN CERTIFICATE-----/,/-----END CERTIFICATE-----/p' \
| sudo tee "$CERT_FILE" >/dev/null

sudo chown ohalo:ohalo "$CERT_FILE"
sudo chmod 0644 "$CERT_FILE"
sudo chcon -t container_file_t "$CERT_FILE" 2>/dev/null || true
```

Verify the certificate:

```bash
openssl x509 -in "$CERT_FILE" -noout -subject -issuer -dates -ext subjectAltName
curl --cacert "$CERT_FILE" -I "https://${HOST}:${PORT}"
```

The certificate SAN must match the exact hostname entered in the DXR Collibra URL.

Example:

```text
DXR URL field: https://collibra.example.com:4444
Certificate SAN: DNS:collibra.example.com
```

Restart the services that use Collibra:

```bash
sudo -iu ohalo podman restart xray-collibra-syncer xray-api
sleep 60
```

Rerun the Collibra sync from the DXR UI.

## 10. Optional Inventory-Based CA Configuration

If supported by the Ohalo Ansible bundle, you can also place custom CAs in a directory and reference it from inventory.

For this single-server inventory, add the setting inside `ohalo.hosts.ohalo-single-server`:

```json
"custom_ca_certificates_dir": "/home/ohaloadmin/dxr-custom-ca"
```

Validate that Ansible sees it:

```bash
python3 - <<'PY'
import json
h=json.load(open("/home/ohaloadmin/inventory.json"))["ohalo"]["hosts"]["ohalo-single-server"]
print(h.get("custom_ca_certificates_dir"))
PY

ansible-inventory -i /home/ohaloadmin/inventory.json --host ohalo-single-server \
| grep -E "custom_ca|xray_collibra"
```

Rerun Ansible:

```bash
ansible-playbook -v -i /home/ohaloadmin/inventory.json -c local --become \
  /home/ohaloadmin/ohalo-ansible/deploy-dxr-single-server-playbook.yml
```

Verify the cert landed in the mounted host path:

```bash
sudo find /opt/xray/certs/ca_certificates -maxdepth 1 -type f -ls
```

## 11. Troubleshooting Collibra TLS

Get the Collibra syncer container ID:

```bash
CID=$(sudo -iu ohalo podman inspect -f '{{.Id}}' xray-collibra-syncer)
```

Read logs:

```bash
sudo journalctl -o cat CONTAINER_ID_FULL="$CID" -n 400
```

Filter for TLS errors:

```bash
sudo journalctl -o cat CONTAINER_ID_FULL="$CID" -n 1000 \
| egrep -i 'x509|certificate|verify|ssl|tls|handshake|pkix|issuer|unknown authority|self[- ]signed|hostname'
```

Common errors:

```text
PKIX path building failed
```

DXR does not trust the Collibra certificate. Confirm the cert is in:

```bash
sudo find /opt/xray/certs/ca_certificates -maxdepth 1 -type f -ls
```

Then restart:

```bash
sudo -iu ohalo podman restart xray-collibra-syncer xray-api
```

```text
No subject alternative DNS name matching ...
```

The URL hostname does not match the certificate SAN. Use the exact hostname from the certificate, or reissue the Collibra cert with the correct SAN.

```text
Certificate was added to keystore
```

The startup importer saw the certificate and added it to the Java truststore. If PKIX errors happened before that line, restart the syncer and retry the sync.

Check the container mount:

```bash
sudo -iu ohalo podman inspect xray-collibra-syncer | grep -A3 -B3 ca_certificates
```

Expected mount:

```text
Source: /opt/xray/certs/ca_certificates
Destination: /certificates
```

## 12. Validate Collibra Credentials

From the DXR host:

```bash
curl --cacert "/opt/xray/certs/ca_certificates/<collibra-hostname>.crt" \
  -u '<collibra-service-account>:<password>' \
  "https://<collibra-hostname>:4444/rest/2.0/users/current" \
  -o /dev/null -w '%{http_code}\n'
```

Expected result:

```text
200
```

Do not commit service account passwords to GitHub. Use environment variables or a secure secret manager.

## 13. Useful Maintenance Commands

List containers:

```bash
sudo -iu ohalo podman ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'
```

Restart core services:

```bash
sudo -iu ohalo podman restart xray-api xray-collibra-syncer
```

Tail API log:

```bash
sudo tail -f /var/log/ohalo/xray-api/xray-api.log
```

Tail Collibra syncer log:

```bash
sudo tail -f /var/log/ohalo/xray-collibra-syncer/xray-collibra-syncer.log
```

Rerun the deployment:

```bash
ansible-playbook -v -i inventory.json -c local --become \
  ohalo-ansible/deploy-dxr-single-server-playbook.yml
```

## 14. Uninstall

The cleanest uninstall on AWS is to terminate the EC2 instance and delete its EBS volumes.

To remove DXR while keeping the VM:

```bash
sudo -iu ohalo podman rm -af
sudo -iu ohalo podman rmi -af

sudo loginctl disable-linger ohalo || true
sudo loginctl terminate-user ohalo || true

sudo rm -rf /opt/xray
sudo rm -rf /var/log/ohalo
sudo rm -rf /folder_datasources
sudo rm -rf /home/ohalo/.local/share/containers
sudo rm -rf /home/ohalo/.config/containers
sudo rm -rf /home/ohalo/.config/systemd/user

sudo rm -f /etc/rsyslog.d/*xray*.conf
sudo rm -f /etc/logrotate.d/*xray*.conf
sudo systemctl restart rsyslog || true
```

Optionally remove the service user:

```bash
sudo userdel -r ohalo
```

## 15. Security Notes

- Rotate any passwords that were pasted into terminals, chat, screenshots, or logs.
- Store `inventory.json` securely. It contains encryption keys and service passwords.
- Do not commit `inventory.json` to GitHub.
- Commit only a sanitized example such as `inventory.example.json`.
- Restrict Collibra and DXR security groups to known source IPs.
- Replace self-signed certificates with CA-signed certificates for production where possible.
