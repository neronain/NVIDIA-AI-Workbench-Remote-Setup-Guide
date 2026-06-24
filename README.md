# NVIDIA AI Workbench Remote Setup Guide

คู่มือฉบับย่อสำหรับตั้งค่า **NVIDIA AI Workbench Remote Location** จากเครื่อง local เช่น macOS/Linux ไปยังเครื่อง remote GPU ผ่าน SSH

เหมาะสำหรับผู้ที่ต้องการใช้เครื่อง GPU workstation, server, DGX Spark, Jetson หรือ remote Ubuntu machine เป็นเครื่องประมวลผลสำหรับ AI Workbench Projects

---

## ภาพรวม

![NVIDIA AI Workbench Remote Setup](nvidia-ai-workbench-remote-setup.png)

NVIDIA AI Workbench ช่วยให้เราสามารถจัดการ AI projects, container runtime, Git workflow, JupyterLab และ remote GPU ได้จาก workflow เดียว โดยสามารถทำงานได้ทั้งบน local machine และ remote machine

ในคู่มือนี้ เราจะตั้งค่า remote machine ให้พร้อมใช้งานกับ AI Workbench ผ่านขั้นตอนหลัก ๆ ดังนี้

```text
Local Machine
→ สร้างหรือใช้ SSH key
→ ส่ง public key ไป remote
→ ทดสอบ SSH key login
→ ติดตั้ง nvwb-cli บน remote
→ ติดตั้ง AI Workbench service บน remote
→ สร้าง context จาก local machine
→ ตรวจสอบ remote context
```

---

## Architecture

```mermaid
flowchart LR
    A[Local Machine<br/>macOS / Linux / WSL] -->|SSH Key Login| B[Remote GPU Machine<br/>Ubuntu / Jetson / Server]
    A -->|nvwb-cli create context| C[NVIDIA AI Workbench Context]
    B -->|nvwb-cli install| D[Workbench Service]
    B -->|Docker / Podman| E[Container Runtime]
    C --> F[AI Workbench Projects]
    F --> G[JupyterLab / Apps / AI Workflows]
```

---

## สิ่งที่ต้องเตรียม

### Local Machine

เครื่องที่ใช้ควบคุม เช่น macOS, Linux หรือ Windows WSL

ต้องมีเครื่องมือพื้นฐาน:

```bash
ssh
ssh-keygen
ssh-copy-id
curl
```

และมี NVIDIA AI Workbench CLI อยู่ที่ประมาณนี้:

```bash
~/.nvwb/bin/nvwb-cli
```

### Remote Machine

เครื่อง remote ที่จะใช้รัน AI workloads เช่น GPU workstation, server หรือ DGX Spark

ควรมี:

```text
- Ubuntu หรือระบบที่ NVIDIA AI Workbench รองรับ
- SSH server เปิดใช้งาน
- User แบบ non-root
- User มีสิทธิ์ sudo
- Internet access สำหรับดาวน์โหลด Workbench CLI
- Docker หรือ Podman หรือให้ AI Workbench installer ติดตั้งให้
```

---

## ตัวแปรที่ใช้ในคู่มือนี้

ก่อนเริ่ม ให้ตั้งค่าตัวแปรบนเครื่อง local

> แก้ค่าด้านล่างให้ตรงกับเครื่องของคุณ

```bash
export REMOTE_NAME="my-remote-gpu-01"
export REMOTE_DESC="My Remote GPU Workstation"
export REMOTE_HOST="<REMOTE_IP>"
export REMOTE_USER="<REMOTE_USER>"
export SSH_PORT="22"
export SSH_KEY="$HOME/.ssh/id_ed25519"
export REMOTE_WB_DIR="/home/<REMOTE_USER>/.nvwb"
export LOCAL_CLI="$HOME/.nvwb/bin/nvwb-cli"
```

ตัวอย่างค่า:

```bash
export REMOTE_NAME="gpu-node-01"
export REMOTE_DESC="Remote GPU Node 01"
export REMOTE_HOST="192.168.x.x"
export REMOTE_USER="ubuntu"
export SSH_PORT="22"
export SSH_KEY="$HOME/.ssh/id_ed25519"
export REMOTE_WB_DIR="/home/ubuntu/.nvwb"
export LOCAL_CLI="$HOME/.nvwb/bin/nvwb-cli"
```

---

# Step 1: ตรวจสอบหรือสร้าง SSH Key

ตรวจสอบว่ามี SSH key แล้วหรือยัง

```bash
ls -la "$SSH_KEY" "$SSH_KEY.pub"
```

ถ้ายังไม่มี ให้สร้างใหม่

```bash
ssh-keygen -t ed25519 -f "$SSH_KEY"
```

สามารถกด Enter ตามค่า default ได้

---

# Step 2: ส่ง Public Key ไปยัง Remote

ใช้คำสั่งนี้เพื่อเพิ่ม public key ไปยัง remote user

```bash
ssh-copy-id -i "$SSH_KEY.pub" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST"
```

ระบบจะถาม password ของ user บนเครื่อง remote

ถ้าสำเร็จจะเห็นประมาณนี้

```text
Number of key(s) added: 1
```

---

# Step 3: ทดสอบ SSH Key Login

ทดสอบว่า local machine สามารถ SSH เข้า remote ด้วย key ได้โดยไม่ต้องใช้ password

```bash
ssh -o BatchMode=yes \
  -i "$SSH_KEY" \
  -p "$SSH_PORT" \
  "$REMOTE_USER@$REMOTE_HOST" \
  'echo KEY_LOGIN_OK; hostname; whoami'
```

ถ้าสำเร็จควรเห็นประมาณนี้

```text
KEY_LOGIN_OK
remote-hostname
remote-user
```

---

# Step 4: ดาวน์โหลด nvwb-cli ไปยัง Remote

คำสั่งนี้จะ SSH เข้า remote แล้วดาวน์โหลด `nvwb-cli` ให้ตรงกับ architecture ของเครื่อง remote

รองรับทั้ง `arm64/aarch64` และ `x86_64/amd64`

```bash
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" '
set -eux

mkdir -p "$HOME/.nvwb/bin"

if [ -e "$HOME/.nvwb/bin/nvwb-cli" ] && [ ! -f "$HOME/.nvwb/bin/nvwb-cli" ]; then
  mv "$HOME/.nvwb/bin/nvwb-cli" "$HOME/.nvwb/bin/nvwb-cli.BAD.$(date +%s)"
fi

ARCH="$(uname -m)"

case "$ARCH" in
  aarch64|arm64)
    ASSET="nvwb-cli-Linux-arm64"
    ;;
  x86_64|amd64)
    ASSET="nvwb-cli-Linux-x64"
    ;;
  *)
    echo "Unsupported architecture: $ARCH"
    exit 1
    ;;
esac

LATEST="$(curl -L -s https://workbench.download.nvidia.com/stable/workbench-cli/LATEST)"

curl -L "https://workbench.download.nvidia.com/stable/workbench-cli/${LATEST}/${ASSET}" \
  --output "$HOME/.nvwb/bin/nvwb-cli"

chmod +x "$HOME/.nvwb/bin/nvwb-cli"

file "$HOME/.nvwb/bin/nvwb-cli"
"$HOME/.nvwb/bin/nvwb-cli" version
'
```

ถ้าถูกต้อง จะเห็น version ของ `nvwb`

ตัวอย่าง:

```text
nvwb 0.xx.x-xx (... linux; arm64 ...)
```

หมายเหตุ:

ใช้คำสั่งนี้

```bash
nvwb-cli version
```

ไม่ใช่

```bash
nvwb-cli --version
```

---

# Step 5: ติดตั้ง NVIDIA AI Workbench บน Remote

ติดตั้ง Workbench service และ dependencies บน remote machine

```bash
ssh -tt -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "sudo -E $REMOTE_WB_DIR/bin/nvwb-cli install --noninteractive --docker --accept"
```

ระบบอาจถาม sudo password ของ remote user

ถ้าสำเร็จจะเห็นประมาณนี้

```text
Starting installation. Please wait.
Downloading binaries...
Installation complete.
```

---

# Step 6: ตรวจสอบว่า Remote ติดตั้งแบบ Full แล้ว

ตรวจ version ของ `nvwb-cli` บน remote

```bash
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "$REMOTE_WB_DIR/bin/nvwb-cli version"
```

ผลลัพธ์ที่ต้องการควรมีคำว่า `full`

ตัวอย่าง:

```text
nvwb 0.xx.x-xx (full; stable; linux; arm64; ...)
```

ถ้าเห็นคำว่า `full` แปลว่า remote machine พร้อมใช้งานกับ AI Workbench แล้ว

---

# Step 7: สร้าง AI Workbench Context จาก Local Machine

สร้าง context บน local machine เพื่อเชื่อมกับ remote machine

```bash
"$LOCAL_CLI" --debug -o json create context \
  --accept-ssh-fingerprints \
  "$REMOTE_NAME" "$REMOTE_HOST" \
  --description "$REMOTE_DESC" \
  --context-workbench-dir "$REMOTE_WB_DIR" \
  --ssh-port "$SSH_PORT" \
  --ssh-key-path "$SSH_KEY" \
  --ssh-username "$REMOTE_USER"
```

ถ้าสำเร็จจะเห็นข้อความประมาณนี้

```json
{
  "message": "Context created successfully."
}
```

---

# Step 8: ตรวจสอบ Context ทั้งหมด

```bash
"$LOCAL_CLI" list contexts
```

ตัวอย่างผลลัพธ์:

```text
NAME           │ DESCRIPTION              │ HOSTNAME       │ STATUS
gpu-node-01    │ Remote GPU Node 01        │ 192.168.x.x    │ ...
```

---

# Step 9: Start หรือเตรียม Context ให้พร้อม

บางกรณีสามารถใช้คำสั่ง internal เพื่อให้ context พร้อมทำงาน

```bash
"$LOCAL_CLI" --debug internal ensure-context-ready "$REMOTE_NAME"
```

จากนั้นตรวจสอบอีกครั้ง

```bash
"$LOCAL_CLI" list contexts
```

---

# คำสั่ง SSH ที่ใช้บ่อย

## SSH เข้า Remote ด้วย Key

```bash
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST"
```

## ทดสอบ Key Login แบบไม่ถาม Password

```bash
ssh -o BatchMode=yes \
  -i "$SSH_KEY" \
  -p "$SSH_PORT" \
  "$REMOTE_USER@$REMOTE_HOST" \
  'echo KEY_LOGIN_OK; hostname; whoami'
```

## ตรวจ Workbench CLI บน Remote

```bash
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "$REMOTE_WB_DIR/bin/nvwb-cli version"
```

---

# Troubleshooting

## 1. Error: unable to authenticate

อาการ:

```text
ssh: unable to authenticate, attempted methods [none publickey], no supported methods remain
```

สาเหตุที่พบบ่อย:

```text
- ยังไม่ได้ส่ง public key ไป remote
- ใช้ remote user ผิด
- ใช้ private key ผิดไฟล์
- remote ไม่ได้เปิด SSH key authentication
```

วิธีแก้:

```bash
ssh-copy-id -i "$SSH_KEY.pub" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST"
```

แล้วทดสอบใหม่:

```bash
ssh -o BatchMode=yes \
  -i "$SSH_KEY" \
  -p "$SSH_PORT" \
  "$REMOTE_USER@$REMOTE_HOST" \
  'echo KEY_LOGIN_OK; hostname; whoami'
```

---

## 2. Error: Process exited with status 127

อาการ:

```text
failed to verify remote context workbench service is available: Process exited with status 127
```

สาเหตุที่พบบ่อย:

```text
- remote ยังไม่มี nvwb-cli
- nvwb-cli อยู่ผิด path
- nvwb-cli ไม่ใช่ executable
- nvwb-cli กลายเป็น directory
- Workbench service ยังไม่ได้ install
```

ตรวจสอบ:

```bash
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  'ls -la ~/.nvwb/bin; file ~/.nvwb/bin/nvwb-cli || true'
```

ถ้า `nvwb-cli` เป็น directory ให้ backup แล้วดาวน์โหลด binary ใหม่ตาม Step 4

---

## 3. Error: sudo ต้องการ terminal

อาการ:

```text
sudo: a terminal is required to read the password
sudo: a password is required
```

วิธีแก้:

ใช้ `ssh -tt` เพื่อเปิด pseudo-terminal

```bash
ssh -tt -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "sudo -E $REMOTE_WB_DIR/bin/nvwb-cli install --noninteractive --docker --accept"
```

---

## 4. Error: alias with context name already exists

อาการ:

```text
an alias with context name '<REMOTE_NAME>' already exists in the ssh config file
```

สาเหตุ:

มี SSH alias ของ context เดิมค้างอยู่ใน `~/.ssh/config`

ตรวจสอบ:

```bash
grep -n -A20 -B5 "$REMOTE_NAME" ~/.ssh/config
```

backup ก่อนแก้ไข:

```bash
cp ~/.ssh/config ~/.ssh/config.backup.$(date +%Y%m%d-%H%M%S)
```

เปิดไฟล์:

```bash
nano ~/.ssh/config
```

ลบบล็อกที่เกี่ยวข้อง เช่น

```sshconfig
Host my-remote-gpu-01
    HostName 192.168.x.x
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

แล้วสร้าง context ใหม่อีกครั้ง

---

## 5. Error: unknown flag --version

อาการ:

```text
Error: unknown flag: --version
```

วิธีแก้:

ใช้คำสั่งนี้แทน

```bash
nvwb-cli version
```

---

## 6. Error: unknown command activate หรือ status

อาการ:

```text
Error: unknown command "activate" for "nvwb"
Error: unknown command "status" for "nvwb"
```

สาเหตุที่พบบ่อย:

```text
- local machine ใช้ nvwb-cli แบบ remote-only
- ยังไม่มี nvwb wrapper สำหรับ interactive shell
- เรียก binary nvwb-cli ตรง ๆ แทน wrapper nvwb
```

แนวทาง:

```text
- ใช้ NVIDIA AI Workbench Desktop App เพื่อจัดการ remote location
- หรือใช้ nvwb-cli พร้อม flag -c และ -p สำหรับ scripting
- ถ้าต้องการใช้ nvwb activate ให้ติดตั้ง full local install บน local machine
```

---

## 7. Error: no such file or directory เมื่อรัน path /home/... บน local

อาการ:

```text
zsh: no such file or directory: /home/<REMOTE_USER>/.nvwb/bin/nvwb-cli
```

สาเหตุ:

กำลังรัน path ของ remote machine บน local machine

วิธีที่ถูกต้อง:

```bash
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "$REMOTE_WB_DIR/bin/nvwb-cli version"
```

---

# Security Notes

อย่า commit ข้อมูลเหล่านี้ลง GitHub:

```text
- Private key เช่น id_ed25519
- Public IP หรือ internal IP จริง ถ้าไม่ต้องการเปิดเผย
- Username จริง
- Hostname ภายในองค์กร
- SSH config จริง
- Log ที่มี fingerprint หรือ path ส่วนตัว
```

แนะนำให้ใช้ placeholder ในเอกสารสาธารณะ เช่น

```text
<REMOTE_IP>
<REMOTE_USER>
<REMOTE_NAME>
<SSH_KEY_PATH>
```

ตัวอย่าง `.gitignore`

```gitignore
# SSH keys
*.pem
id_rsa
id_rsa.pub
id_ed25519
id_ed25519.pub

# Local env
.env
.env.local

# Logs
*.log

# macOS
.DS_Store
```

---

# Useful Commands Summary

```bash
# 1. Set variables
export REMOTE_NAME="my-remote-gpu-01"
export REMOTE_DESC="My Remote GPU Workstation"
export REMOTE_HOST="<REMOTE_IP>"
export REMOTE_USER="<REMOTE_USER>"
export SSH_PORT="22"
export SSH_KEY="$HOME/.ssh/id_ed25519"
export REMOTE_WB_DIR="/home/<REMOTE_USER>/.nvwb"
export LOCAL_CLI="$HOME/.nvwb/bin/nvwb-cli"

# 2. Create SSH key if needed
ssh-keygen -t ed25519 -f "$SSH_KEY"

# 3. Copy public key to remote
ssh-copy-id -i "$SSH_KEY.pub" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST"

# 4. Test key login
ssh -o BatchMode=yes \
  -i "$SSH_KEY" \
  -p "$SSH_PORT" \
  "$REMOTE_USER@$REMOTE_HOST" \
  'echo KEY_LOGIN_OK; hostname; whoami'

# 5. Check remote CLI
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "$REMOTE_WB_DIR/bin/nvwb-cli version"

# 6. Install Workbench on remote
ssh -tt -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "sudo -E $REMOTE_WB_DIR/bin/nvwb-cli install --noninteractive --docker --accept"

# 7. Create context
"$LOCAL_CLI" --debug -o json create context \
  --accept-ssh-fingerprints \
  "$REMOTE_NAME" "$REMOTE_HOST" \
  --description "$REMOTE_DESC" \
  --context-workbench-dir "$REMOTE_WB_DIR" \
  --ssh-port "$SSH_PORT" \
  --ssh-key-path "$SSH_KEY" \
  --ssh-username "$REMOTE_USER"

# 8. List contexts
"$LOCAL_CLI" list contexts
```

---

# Recommended Repository Structure

```text
.
├── README.md
├── assets/
│   └── nvidia-ai-workbench-remote-setup.png
├── scripts/
│   ├── 01-copy-ssh-key.sh
│   ├── 02-install-remote-cli.sh
│   ├── 03-install-workbench-remote.sh
│   └── 04-create-context.sh
└── .gitignore
```

---

# Optional: Example Script

สร้างไฟล์:

```text
scripts/install-remote-workbench.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${REMOTE_NAME:?Missing REMOTE_NAME}"
: "${REMOTE_DESC:?Missing REMOTE_DESC}"
: "${REMOTE_HOST:?Missing REMOTE_HOST}"
: "${REMOTE_USER:?Missing REMOTE_USER}"
: "${SSH_PORT:=22}"
: "${SSH_KEY:?Missing SSH_KEY}"
: "${REMOTE_WB_DIR:?Missing REMOTE_WB_DIR}"
: "${LOCAL_CLI:?Missing LOCAL_CLI}"

echo "[1/5] Testing SSH key login..."
ssh -o BatchMode=yes \
  -i "$SSH_KEY" \
  -p "$SSH_PORT" \
  "$REMOTE_USER@$REMOTE_HOST" \
  'echo KEY_LOGIN_OK; hostname; whoami'

echo "[2/5] Installing nvwb-cli on remote..."
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" '
set -eux
mkdir -p "$HOME/.nvwb/bin"

if [ -e "$HOME/.nvwb/bin/nvwb-cli" ] && [ ! -f "$HOME/.nvwb/bin/nvwb-cli" ]; then
  mv "$HOME/.nvwb/bin/nvwb-cli" "$HOME/.nvwb/bin/nvwb-cli.BAD.$(date +%s)"
fi

ARCH="$(uname -m)"
case "$ARCH" in
  aarch64|arm64)
    ASSET="nvwb-cli-Linux-arm64"
    ;;
  x86_64|amd64)
    ASSET="nvwb-cli-Linux-x64"
    ;;
  *)
    echo "Unsupported architecture: $ARCH"
    exit 1
    ;;
esac

LATEST="$(curl -L -s https://workbench.download.nvidia.com/stable/workbench-cli/LATEST)"

curl -L "https://workbench.download.nvidia.com/stable/workbench-cli/${LATEST}/${ASSET}" \
  --output "$HOME/.nvwb/bin/nvwb-cli"

chmod +x "$HOME/.nvwb/bin/nvwb-cli"
"$HOME/.nvwb/bin/nvwb-cli" version
'

echo "[3/5] Installing AI Workbench on remote..."
ssh -tt -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "sudo -E $REMOTE_WB_DIR/bin/nvwb-cli install --noninteractive --docker --accept"

echo "[4/5] Verifying remote install..."
ssh -i "$SSH_KEY" -p "$SSH_PORT" "$REMOTE_USER@$REMOTE_HOST" \
  "$REMOTE_WB_DIR/bin/nvwb-cli version"

echo "[5/5] Creating AI Workbench context..."
"$LOCAL_CLI" --debug -o json create context \
  --accept-ssh-fingerprints \
  "$REMOTE_NAME" "$REMOTE_HOST" \
  --description "$REMOTE_DESC" \
  --context-workbench-dir "$REMOTE_WB_DIR" \
  --ssh-port "$SSH_PORT" \
  --ssh-key-path "$SSH_KEY" \
  --ssh-username "$REMOTE_USER"

echo "Done."
"$LOCAL_CLI" list contexts
```

ใช้งาน:

```bash
chmod +x scripts/install-remote-workbench.sh

export REMOTE_NAME="my-remote-gpu-01"
export REMOTE_DESC="My Remote GPU Workstation"
export REMOTE_HOST="<REMOTE_IP>"
export REMOTE_USER="<REMOTE_USER>"
export SSH_PORT="22"
export SSH_KEY="$HOME/.ssh/id_ed25519"
export REMOTE_WB_DIR="/home/<REMOTE_USER>/.nvwb"
export LOCAL_CLI="$HOME/.nvwb/bin/nvwb-cli"

./scripts/install-remote-workbench.sh
```

---

# Official References

```text
NVIDIA AI Workbench User Guide
NVIDIA AI Workbench Remote Locations
NVIDIA AI Workbench Ubuntu Remote Install
NVIDIA AI Workbench CLI Scripting
NVIDIA AI Workbench Troubleshooting
```

---

# License

This guide is provided for educational and operational reference.

You may adapt it for your own internal or public documentation.

จาก [neronain](https://github.com/neronain)

