<img src="Java%20Version%20EA%20Icon.png" alt="Java Version EA" width="128">

# Java Version EA
![platform][platform-Jamf-shield] ![language][language-zshell-shield]

**macOS** extension attribute for use in **Jamf** that reports every installed Java version and its vendor.

---

## Overview

| Extension Attribute | Java Version | Java Vendor | Multiple JDKs |
|---------------------|--------------|-------------|---------------|
| [Java Version EA](Java%20Version%20EA.zsh) | ✅ | ✅ | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [Where It Looks](#where-it-looks)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Lists every Java Virtual Machine installed on the Mac computer
- Reports the version and full vendor name of each one, one per line
- Returns `Java not installed` when no JVMs are found

---

## Where It Looks

**Java home tool:**
```
/usr/libexec/java_home -V
```

**System-level paths:**
- `/Library/Java/JavaVirtualMachines/`

---

## How It Works

1. **List installed JVMs**
   - Runs `java_home -V`, which writes its JVM list to stderr, so stderr is redirected into the pipe

2. **Keep only the JVM lines**
   - `awk` matches indented lines that start with a version number, skipping the header and the trailing default JVM path

3. **Pull version and vendor**
   - Splits each line on `"` so the vendor is the first quoted field, and the version is the first word before it
   - Example output:
     ```
     21.0.1 Oracle Corporation
     17.0.9 Azul Systems, Inc.
     ```

4. **Return the result**
   - Echoes the list, or `Java not installed`, inside `<result>` tags for Jamf Pro

---

## Usage

Intended to be deployed as a Jamf Pro extension attribute:

- Runs as root during inventory update
- Data Type: String, Input Type: Script
- All managed Mac computers

---

## Notes for Developers

- `java_home -V` prints to stderr, so `2>&1` is required or the result will always be empty
- Since the EA runs as root, JVMs installed only in a user's `~/Library/Java/JavaVirtualMachines/` aren't reported
- Splitting on `"` keeps vendor names with spaces or commas intact (e.g. `Azul Systems, Inc.`)

[platform-Jamf-shield]: https://img.shields.io/badge/platform-Jamf-blue
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green
