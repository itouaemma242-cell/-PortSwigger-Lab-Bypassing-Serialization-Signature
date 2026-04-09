# -PortSwigger-Lab-Bypassing-Serialization-Signature
This project documents my journey solving a complex Web Security Academy lab involving Insecure Deserialization and HMAC Signature Bypass. It wasn't a straight line—it was a battle against syntax, environment variables, and even the terminal itself.
# **🛠 Tools Used**

# **Burp Suite** (Proxy & Repeater)

# **Kali Linux**

# **PHPGGC** (PHP Generic Gadget Chains)

# **Python & PHP** (for custom signing scripts)

# **Vim/Nano** (the real bosses 💀)

# **🧗 The Journey (The "Human" Part)**

# I spent hours stuck on this. If you check the commit history or my notes, you'll see the reality of pentesting:

# **The Key Hunt**: Spent 1 hour searching for a SECRET_KEY in phpinfo.php only to realize I was looking at a documentation page instead of the lab instance. **Lesson learned: Always verify your scope.**

# **The Syntax War**: Fought against Python IndentationError and missing PHP semicolons.

# **The Vim Trap**: Yes, I got stuck in Vim. Yes, I had to learn :wq! the hard way.

# **💡 Technical Breakthrough**

# The core of the exploit was realizing that even with a signed cookie, possessing the SECRET_KEY allows an attacker to re-sign a malicious payload.

# 1. **Recon**: Found the secret key leaked in environment variables.

# 2. **Payload**: Generated a Symfony RCE gadget chain via PHPGGC.

# 3. **Signing**: Wrote a custom script to generate a valid HMAC SHA-1 signature.

# 4. **Execution**: Successfully deleted /home/carlos/morale.txt.

# **📜 Lessons Learned**

"Pentesting is 5% exploit and 95% persistence.”

This lab taught me that technical skills are nothing without **patience**. Debugging a script for 30 minutes just for a missing ; is part of the job.
