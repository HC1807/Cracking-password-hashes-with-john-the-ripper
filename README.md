# Cracking-password-hashes-with-john-the-ripper
This project demonstrates the use of John the Ripper, a widely used password auditing and recovery tool, to analyze the strength of password hashes in a controlled and authorized environment. The primary objective is to highlight the risks of weak password practices and show how different cracking techniques (dictionary attacks, brute force)

# Legitimate Uses

* Authorized security assessments/audits

  Evaluate password strength within an environment only when you have written permission. Helps identify weak hashes and accounts that need remediation.

* Defensive security research

  Study attacker techniques in a lab to improve defenses, detection logic, and incident response playbooks.

* Security training & education

  Teach students or staff about hashing, salt, password policies, and why certain passwords are weak — using synthetic data and controlled demos.

* Compliance verification & reporting

  Demonstrate adherence (or gaps) to security standards and policies (e.g., checking if weak password hashes are present) for internal compliance audits.

* Algorithm / configuration testing

  Compare hashing algorithms (bcrypt, Argon2, PBKDF2) and parameter choices in a lab to recommend secure configurations.

  # Features
  * Capture conceptual password-audit workflows and lab best practices (educational).

  * Synthetic demo data only — includes sample hash files and small wordlists for safe experiments.

  * Parser utility to convert raw tool output into structured JSON/Markdown summaries.

  * Reporting templates to produce both executive-friendly and technical reports.

  * Clear repo structure (docs/, samples/, scripts/, reports/) for reproducible demos.

  * Authorization template requiring written permission before any testing.

  * Ethics & legal guidance documenting acceptable scope and responsible disclosure steps.

  # Code :
  # Prepare the directory structure
       mkdir -p password_audit/samples/sample_hashes
       mkdir -p password_audit/samples/wordlists
       mkdir -p password_audit/reports
       mkdir -p password_audit/scripts
       cd password_audit
  # create demo hashes
      cat > samples/sample_hashes/demo_hashes.txt <<EOL
      $(echo -n "password123" | sha256sum | awk '{print $1}')
      $(echo -n "letmein" | sha256sum | awk '{print $1}')
      $(echo -n "qwerty" | sha256sum | awk '{print $1}')
      EOL
  # Create a small demo wordlist
      cat > samples/wordlists/demo_wordlist.txt <<EOL
      password123
      123456
      admin
      letmein
      test
# Create the Python Script
    nano scripts/educational_password_audit.py
# Run the Python Script
    cd scripts

    python3 educational_password_audit.py
# Expected output
    Reading sample hashes...
    Loaded 3 hashes
    Reading demo wordlist...
    Loaded 6 words
    Performing educational password audit...
    Saving audit report...
    Report saved to reports/audit_report.json
    Audit complete!

   
  
