# Linux File Permissions — Security Audit & Authorization Management

**Author:** Irvin Matthew Oseo  
**Platform:** Google Cybersecurity Professional Certificate — Course 4 (Tools of the Trade: Linux and SQL)  
**Category:** Linux Security · File System Authorization · Access Control  
**Tools:** Linux Bash Shell · chmod · ls -la  
**Status:** ✅ Completed  

---

## Project Description

As a security professional supporting a research team at a large organization, I was tasked with auditing and correcting file and directory permissions in the `/home/researcher2/projects` directory. The goal was to ensure that only authorized users and groups had appropriate access — enforcing the **principle of least privilege** across the file system.

This involved:
- Inspecting current permissions using `ls -l` and `ls -la`
- Identifying files with excessive or incorrect permissions
- Modifying permissions using `chmod` to remove unauthorized access
- Securing a hidden archived file against any write access
- Restricting directory access to a single authorized user

---

## Understanding the 10-Character Permission String

Every file and directory in Linux has a 10-character permission string. Here's how to read it:

```
drwxrwxrwx
│├──┤├──┤├──┤
│ │   │   └── Other (all other users): read, write, execute
│ │   └─────── Group: read, write, execute  
│ └─────────── User (owner): read, write, execute
└───────────── File type: d=directory, -=regular file
```

**Permission characters:**
| Symbol | Meaning |
|--------|---------|
| `r` | Read — can view file contents or list directory |
| `w` | Write — can modify file or create/delete in directory |
| `x` | Execute — can run file as program or enter directory |
| `-` | Permission not granted |

**Real example from this audit:**
```
-rw-rw-rw-  →  Regular file, user=rw, group=rw, other=rw  ← SECURITY RISK
-rw-r-----  →  Regular file, user=rw, group=r, other=none  ← Secure
drwx--x---  →  Directory, user=rwx, group=x, other=none
```

---

## Task 1 — Check File and Directory Permissions

### Objective
Examine all existing permissions in the `/home/researcher2/projects` directory to identify any misconfigurations.

### Commands Used

**Navigate to the projects directory:**
```bash
cd projects
```

**List files with permissions:**
```bash
ls -l
```

### Output
```
total 20
drwx--x--- 2 researcher2 research_team 4096 Oct 14 18:40 drafts
-rw-rw-rw- 1 researcher2 research_team   46 Oct 14 18:40 project_k.txt
-rw-r----- 1 researcher2 research_team   46 Oct 14 18:40 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 Oct 14 18:40 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 Oct 14 18:40 project_t.txt
```

**Check for hidden files:**
```bash
ls -la
```

### Findings
| File | Permissions | Owner | Group | Issue Found |
|------|-------------|-------|-------|-------------|
| `drafts/` | `drwx--x---` | researcher2 | research_team | Group has execute — needs review |
| `project_k.txt` | `-rw-rw-rw-` | researcher2 | research_team | ⚠️ Other has write access |
| `project_m.txt` | `-rw-r-----` | researcher2 | research_team | ⚠️ Group has read — should be none |
| `project_r.txt` | `-rw-rw-r--` | researcher2 | research_team | ✅ Acceptable |
| `project_t.txt` | `-rw-rw-r--` | researcher2 | research_team | ✅ Acceptable |
| `.project_x.txt` | `-rw--w----` | researcher2 | research_team | ⚠️ Hidden file — user & group have write |

**Key finding:** The file group owner for all files is **research_team**.  
**Hidden file discovered:** `.project_x.txt` — hidden files start with `.` and only appear with `ls -la`.

---

## Task 2 — Remove Unauthorized Write Permissions

### Objective
No files should allow **other** users (anyone outside the owner and group) to write to them.

### Issue Identified
`project_k.txt` had permissions `-rw-rw-rw-` — **other users had full write access**, which is a critical security misconfiguration. Any user on the system could modify this research file.

### Fix Applied
```bash
chmod o-w project_k.txt
```

**Command breakdown:**
| Part | Meaning |
|------|---------|
| `chmod` | Change file mode (permissions) |
| `o` | Target: other (all users outside owner and group) |
| `-` | Remove the specified permission |
| `w` | Write permission |
| `project_k.txt` | Target file |

### Result
```
-rw-rw-r-- 1 researcher2 research_team 46 project_k.txt
```
Other users can now only **read** the file — write access removed. ✅

---

### Second Issue: project_m.txt — Restricted File

`project_m.txt` is a restricted research file. Only the **user (researcher2)** should have read and write access. The group had read permissions which needed to be removed.

**Before:**
```
-rw-r----- → group has read access ⚠️
```

### Fix Applied
```bash
chmod g-r project_m.txt
```

**Command breakdown:**
| Part | Meaning |
|------|---------|
| `g` | Target: group (research_team) |
| `-` | Remove the specified permission |
| `r` | Read permission |

### Result
```
-rw------- 1 researcher2 research_team 46 project_m.txt
```
Only researcher2 can read or write this file. ✅

---

## Task 3 — Secure Hidden Archived File

### Objective
The hidden file `.project_x.txt` is an **archived file** — it should not be written to by anyone. Both the user and group should retain read access only.

### Issue Identified
```bash
ls -la
```
```
-rw--w---- 1 researcher2 research_team 46 .project_x.txt
```
- **User** had write permissions — should be read only
- **Group** had write permissions — should be read only

### Fix Applied
```bash
chmod u-w,g-w,g+r .project_x.txt
```

**Command breakdown:**
| Part | Meaning |
|------|---------|
| `u-w` | Remove write from user |
| `,` | Apply multiple changes in one command |
| `g-w` | Remove write from group |
| `g+r` | Add read to group (ensure read is retained) |

### Result
```
-r--r----- 1 researcher2 research_team 46 .project_x.txt
```
Both user and group can read but not write. Other has no access. ✅

---

## Task 4 — Restrict Directory Access

### Objective
The `drafts` directory should only be accessible to **researcher2**. No other user or group should be able to enter or execute within it.

### Issue Identified
```bash
ls -l
```
```
drwx--x--- 2 researcher2 research_team 4096 drafts
```
The **group (research_team) had execute permissions** — meaning any group member could enter the drafts directory and access its contents. This violated the access control policy.

### Fix Applied
```bash
chmod g-x drafts
```

**Command breakdown:**
| Part | Meaning |
|------|---------|
| `g` | Target: group |
| `-` | Remove the specified permission |
| `x` | Execute permission (required to enter a directory) |

### Result
```
drwx------ 2 researcher2 research_team 4096 drafts
```
Only researcher2 can access the drafts directory. ✅

---

## Summary of Changes

| File/Directory | Issue Found | Command Applied | Result |
|----------------|-------------|-----------------|--------|
| `project_k.txt` | Other had write access | `chmod o-w project_k.txt` | Other = read only |
| `project_m.txt` | Group had read access | `chmod g-r project_m.txt` | Group = no access |
| `.project_x.txt` | User & group had write | `chmod u-w,g-w,g+r .project_x.txt` | Read only for both |
| `drafts/` | Group had execute | `chmod g-x drafts` | Only researcher2 can enter |

---

## chmod Quick Reference

```bash
# Syntax
chmod [who][operator][permission] filename

# Who
u = user (owner)
g = group
o = other
a = all (user + group + other)

# Operator
+ = add permission
- = remove permission
= = set exact permission

# Permission
r = read
w = write
x = execute

# Examples
chmod o-w file.txt      # Remove write from other
chmod g-r file.txt      # Remove read from group
chmod u-w,g-w file.txt  # Remove write from user and group
chmod g-x directory/    # Remove execute from group on directory
chmod 644 file.txt      # Numeric: user=rw, group=r, other=r
```

---

## SOC Applications — Why This Matters

| Lab Task | Real Security Equivalent |
|----------|--------------------------|
| `ls -la` to find hidden files | Detecting hidden malware or config files during forensic investigation |
| Removing `other` write access | Hardening endpoints before deployment — CIS Benchmark compliance |
| Restricting group permissions | Enforcing least privilege after insider threat detection |
| Locking down archived files | Protecting evidence integrity during incident response |
| Restricting directory execute | Containing lateral movement by limiting directory traversal |

---

## Key Takeaways

1. **`ls -la` is essential** — without the `-a` flag, hidden files (starting with `.`) are invisible and could hide malicious content or misconfigured permissions
2. **Other permissions are the biggest risk** — any file with `o+w` is writable by every user on the system — this is a critical misconfiguration
3. **Directories need execute to enter** — removing `x` from a group on a directory locks them out completely, even if they have `r` or `w`
4. **Multiple chmod changes in one command** — `chmod u-w,g-w,g+r` is more efficient and reduces the risk of leaving a file in an intermediate insecure state
5. **Principle of least privilege** — every permission change in this audit was guided by one question: *does this user/group actually need this access to do their job?*

---

*Part of the [Security Investigations Portfolio](../README.md) — Irvin Matthew Oseo*
