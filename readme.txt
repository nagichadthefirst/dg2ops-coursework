==============================================================================
DG2OPS - SECURE NETWORK AND OPERATING SYSTEMS
COURSEWORK SUBMISSION README
==============================================================================

Group Members:
- Saeedur Rahman (230199831)
- Ali Yousif (240196295)
- Isma'il Ahmed (250182572)

Submitted Files:
- bankersalgo.c         (Activity 1: Banker's Algorithm + TLS Service)
- summer_ball_gate.py   (Activity 2: Summer Ball Secure E-Ticket System)
- readme.txt            (Build and execution instructions)
- Group Report (.pdf)   (Documentation and contribution table)
- recording (.mp4)

==============================================================================
ACTIVITY 1: OSLAND - BANKER'S ALGORITHM & TLS SERVICE (bankersalgo.c)
==============================================================================

Prerequisites:
- Run inside the supplied VS Code Dev Container (or any Linux environment with
  gcc and OpenSSL development libraries: sudo apt install libssl-dev).

1. Compile:
    "gcc -std=c11 -Wall -Wextra bankersalgo.c -o bankersalgo -lssl -lcrypto"

2. Run in Local Mode (Interactive Menu):
    "gcc -std=c11 -Wall -Wextra bankersalgo.c -o bankersalgo -lssl -lcrypto && ./bankersalgo"

   Menu options:
    1 - Display Resource State (Allocation, Maximum, Need, Available, Total)
    2 - Run Safety Algorithm
    3 - Request Resources (e.g., PID 4 with "3 3 0" for unsafe/rollback;
        PID 1 with "1 0 2" for safe/granted)
    4 - Release Resources (e.g., PID 1 with "5 0 0" for invalid;
        PID 1 with "1 0 0" for valid)
    5 - Validate State
    6 - Exit

3. Run in TLS Client-Server Mode:

   a) Generate a self-signed certificate for localhost:
      openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem \
          -days 365 -nodes -subj "/CN=localhost" \
          -addext "subjectAltName=DNS:localhost"

   b) Start the TLS server (Terminal 1):
      export OSLAND_TOKEN=osland-coursework-2026
      export OSLAND_CLIENT_ID=student01
      ./bankersalgo server 8443 cert.pem key.pem

   c) Send requests from the TLS client (Terminal 2):
      export OSLAND_TOKEN=osland-coursework-2026

      # Unsafe request (denied and rolled back)
      ./bankersalgo client localhost 8443 cert.pem student01 4 3 3 0

      # Valid safe request (granted)
      ./bankersalgo client localhost 8443 cert.pem student01 1 1 0 2

      # Failed authentication (wrong client ID)
      ./bankersalgo client localhost 8443 cert.pem wronguser 1 1 0 2

      # Malformed request
      (printf "AUTH student01 osland-coursework-2026\nBADREQUEST\n"; sleep 1) \
          | openssl s_client -connect localhost:8443 -CAfile cert.pem -quiet

      # Disconnected client (closes immediately)
      openssl s_client -connect localhost:8443 -CAfile cert.pem -quiet </dev/null

==============================================================================
ACTIVITY 2: SUMMER BALL E-TICKET SYSTEM (summer_ball_gate.py)
==============================================================================

Prerequisites:
- Python 3.10 or newer.
- Install required packages:
    pip install cryptography "qrcode[pil]" opencv-python

  (If installing inside the Linux Dev Container and prompted with an
   externally-managed-environment error, append --break-system-packages.)

Configuration:
- STUDENT_ID is configured at the top of summer_ball_gate.py as "230199831".

Run the Test Suite:
- Run all 3 parts (all 16 tests — Gate 1, Gate 2, and Gate 3):
    python summer_ball_gate.py

- Optional individual part runs:
    python summer_ball_gate.py 1    # Part 1 only (Tests 1-4: Ed25519)
    python summer_ball_gate.py 2    # Parts 1-2 (Tests 1-10: + TOTP, QR, TLS)

Expected Result:
- All 16 of 16 tests report PASS in the final summary banner.
==============================================================================
