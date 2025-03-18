## ❓ FAQ

**1. Do I need to scan the WhatsApp QR code every time?**  
No, after the first scan, your session is remembered unless you log out or clear browser data.

---

**2. Why do I need a self-hosted runner?**  
`pywhatkit` opens WhatsApp Web in a browser, which GitHub’s cloud runners don’t support. A self-hosted runner allows GUI/browser access, making automation possible.

---

**3. Is my phone number exposed?**  
No, your phone number is securely stored in GitHub Secrets and accessed via environment variables in your workflow. It is not exposed in code or commits.

---

**4. Can I use this to send bulk messages?**  
Currently, the project supports sending to one number at a time. You can extend it by reading numbers from a file (e.g., CSV) and looping through them.

---

**5. Is this project free to use?**  
Yes, `pywhatkit` is free and open-source. GitHub Actions and GitHub Secrets are free for public repositories. Using a self-hosted runner has no cost if you're using your own system.

---

Feel free to ask more questions by opening an [Issue](https://github.com/klakshman318/pywhatkit-whatsapp-integration/issues).
