# Class 2 — Test Evidence

## Test 1: Valid Configuration (`valid.env.example`) — PASS
**Command:**
```bash
python3 validator.py valid.env
echo "Exit code: $?"
Configuration accepted
Exit code: 0
```

## Test 2: Broken Configuration (`messy.env.example`) — PASS
**Command:**
```bash
python3 validator.py messy.env.example
echo "Exit code: $?"
Invalid key convention for key dbhost
APP_PORT must be an integer
DEBUG must be false
DB_PASSWORD must not be empty
Exit code: 1
```

## Test 3: Bad Port (`wrong-port.env.example`) — PASS
**Command:**
```bash
python3 validator.py wrong-port.env.example
echo "Exit code: $?"
APP_PORT must be an integer between 1024 and 65535.
Exit code: 1
```

## Test 4: Missing Required Key (`wrong-port.env.example`) — PASS
**Command:**
```bash
python3 validator.py missing.env.example
echo "Exit code: $?"
DB_HOST must not be empty
Exit code: 1
```