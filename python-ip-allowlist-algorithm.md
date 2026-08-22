# Python Algorithm — Automated IP Allow List Management

**Author:** Irvin Matthew Oseo  
**Platform:** Google Cybersecurity Professional Certificate — Course 7 (Automate Cybersecurity Tasks with Python)  
**Category:** Python Automation · Access Control · Security Scripting  
**Tools:** Python 3 · File I/O · String/List manipulation  
**Status:** ✅ Completed  

---

## Project Description

At my organization, access to restricted content is controlled through an allow list of approved IP addresses stored in `allow_list.txt`. A separate remove list identifies IP addresses that should no longer have access to this restricted content.

I developed a Python algorithm to **automate the process of updating the allow list** — reading the file, removing unauthorized IP addresses, and writing the updated list back to the file. This eliminates the risk of human error in manual access control updates and ensures revoked access takes effect immediately.

---

## Problem Statement

| File | Purpose |
|------|---------|
| `allow_list.txt` | Contains all IP addresses currently permitted to access restricted content |
| `remove_list` | Contains IP addresses whose access has been revoked and must be removed |

**Goal:** Automatically cross-reference both lists and remove any IP address from `allow_list.txt` that appears in `remove_list` — then write the updated list back to the file.

---

## Full Algorithm

```python
# Assign the allow list file name to a variable
import_file = "allow_list.txt"

# Define the list of IP addresses to remove
remove_list = ["192.168.97.226", "192.168.158.170", "192.168.201.40", "192.168.58.57"]

# Step 1: Open and read the allow list file
with open(import_file, "r") as file:
    ip_addresses = file.read()

# Step 2: Convert the string into a list
ip_addresses = ip_addresses.split()

# Step 3: Iterate through the remove list and remove matching IPs
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)

# Step 4: Convert the list back to a string
ip_addresses = "\n".join(ip_addresses)

# Step 5: Write the updated list back to the file
with open(import_file, "w") as file:
    file.write(ip_addresses)
```

---

## Step-by-Step Breakdown

### Step 1 — Open the Allow List File

```python
import_file = "allow_list.txt"

with open(import_file, "r") as file:
    ip_addresses = file.read()
```

**What this does:**
- `import_file` stores the filename as a string variable — using a variable instead of hardcoding the filename makes the script easier to maintain and reuse
- `with open(import_file, "r") as file:` opens the file in **read mode** (`"r"`)
- The `with` statement automatically **closes the file** after the block executes, preventing resource leaks — a security best practice
- `.read()` converts the entire file contents into a **single string** stored in `ip_addresses`

**Why `with` instead of just `open()`:**

| Approach | Risk |
|----------|------|
| `open()` without `with` | File stays open if code crashes — potential data corruption or resource leak |
| `with open()` | File always closes cleanly — even if an error occurs inside the block |

---

### Step 2 — Convert String to List

```python
ip_addresses = ip_addresses.split()
```

**What this does:**
- `.split()` breaks the string into individual elements wherever whitespace appears
- Each IP address (separated by spaces or newlines in the file) becomes its own **list element**
- The result is reassigned back to `ip_addresses`

**Before `.split()`:**
```
"192.168.1.1 192.168.2.2 192.168.97.226 192.168.158.170"
```

**After `.split()`:**
```python
["192.168.1.1", "192.168.2.2", "192.168.97.226", "192.168.158.170"]
```

**Why this matters:** The `.remove()` method in Step 3 works on **lists**, not strings. Converting to a list is essential for targeted IP removal.

---

### Step 3 — Iterate and Remove Unauthorized IPs

```python
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)
```

**What this does:**
- `for element in remove_list:` loops through every IP address in the remove list
- `if element in ip_addresses:` checks whether the IP exists in the allow list **before** attempting removal — this prevents a `ValueError` if the IP isn't found
- `.remove(element)` removes the **first matching occurrence** of that IP from the list

**Why the `if` check is critical:**

```python
# Without the if check — this crashes if IP not in list:
ip_addresses.remove("192.168.99.99")  # ValueError: list.remove(x): x not in list

# With the if check — safe:
if "192.168.99.99" in ip_addresses:
    ip_addresses.remove("192.168.99.99")  # Only runs if IP exists
```

**Trace example:**

| Iteration | element | In allow list? | Action |
|-----------|---------|----------------|--------|
| 1 | 192.168.97.226 | ✅ Yes | Removed |
| 2 | 192.168.158.170 | ✅ Yes | Removed |
| 3 | 192.168.201.40 | ✅ Yes | Removed |
| 4 | 192.168.58.57 | ✅ Yes | Removed |

---

### Step 4 — Convert List Back to String

```python
ip_addresses = "\n".join(ip_addresses)
```

**What this does:**
- `.join()` combines all list elements back into a **single string**
- `"\n"` is the separator — places each IP address on its own **new line** in the file
- The result is reassigned to `ip_addresses`

**Before `.join()`:**
```python
["192.168.1.1", "192.168.2.2", "192.168.3.3"]
```

**After `.join()`:**
```
192.168.1.1
192.168.2.2
192.168.3.3
```

**Why not just write the list directly?**  
The `.write()` method only accepts **strings** — writing a list directly raises a `TypeError`. Converting back to a string first is required.

---

### Step 5 — Write Updated List Back to File

```python
with open(import_file, "w") as file:
    file.write(ip_addresses)
```

**What this does:**
- Opens `allow_list.txt` in **write mode** (`"w"`) — this **overwrites** the entire file with new content
- `.write(ip_addresses)` writes the updated string (with unauthorized IPs removed) to the file
- The `with` statement closes the file cleanly after writing

**Read vs Write mode comparison:**

| Mode | Parameter | Behavior |
|------|-----------|----------|
| Read | `"r"` | Opens file for reading — does not modify content |
| Write | `"w"` | Opens file for writing — **replaces all existing content** |
| Append | `"a"` | Opens file for writing — adds to end of existing content |

---

## Before and After

**allow_list.txt BEFORE:**
```
192.168.1.1
192.168.2.2
192.168.97.226
192.168.158.170
192.168.201.40
192.168.58.57
192.168.3.3
```

**remove_list:**
```python
["192.168.97.226", "192.168.158.170", "192.168.201.40", "192.168.58.57"]
```

**allow_list.txt AFTER algorithm runs:**
```
192.168.1.1
192.168.2.2
192.168.3.3
```

4 unauthorized IP addresses successfully removed. ✅

---

## SOC Applications — Why This Matters

| Algorithm Step | Real SOC / Security Equivalent |
|---------------|-------------------------------|
| Read allow list file | Pull current firewall whitelist or SIEM watchlist |
| Cross-reference remove list | Compare against threat intel feed of known malicious IPs |
| Remove matching IPs | Automated blocklist update after IOC identification |
| Write updated file | Push updated policy to firewall or access control system |
| `if element in list` check | Defensive coding — prevent script crashes during incident response |

**Real-world scenario:** During an incident response, threat intelligence identifies 50 malicious IP addresses. Instead of manually removing each one from the firewall allowlist, this algorithm automates the entire process — reducing response time from hours to seconds and eliminating human error.

---

## Key Python Concepts Demonstrated

| Concept | Used In | Purpose |
|---------|---------|---------|
| `with open()` | Steps 1 & 5 | Safe file handling — auto-closes file |
| `.read()` | Step 1 | Convert file to string |
| `.split()` | Step 2 | Convert string to list for manipulation |
| `for` loop | Step 3 | Iterate through remove list |
| `if in` conditional | Step 3 | Prevent ValueError on missing elements |
| `.remove()` | Step 3 | Remove specific element from list |
| `.join()` | Step 4 | Convert list back to string for writing |
| `.write()` | Step 5 | Overwrite file with updated content |

---

## Summary

I created a Python algorithm that automates IP access control management by:

1. **Opening** `allow_list.txt` and reading its contents into a string
2. **Converting** the string into a list for element-level manipulation
3. **Iterating** through `remove_list` and safely removing each matching IP using a conditional check
4. **Joining** the updated list back into a formatted string
5. **Writing** the revised allow list back to the file, replacing its contents

This algorithm directly supports the **principle of least privilege** — automatically ensuring that revoked users lose access immediately without manual intervention. It also demonstrates **defensive coding practices** with the `if element in ip_addresses` check to prevent runtime errors during execution.

---

## Skills Demonstrated

- ✅ Python file I/O — reading and writing files securely
- ✅ String manipulation — `.read()`, `.split()`, `.join()`
- ✅ List operations — iteration, conditional checking, `.remove()`
- ✅ `for` loops and conditional logic
- ✅ Defensive programming — error prevention with `if in` check
- ✅ Security automation — access control list management
- ✅ Principle of least privilege applied through code

---

*Part of the [Security Investigations Portfolio](../README.md) — Irvin Matthew Oseo*
