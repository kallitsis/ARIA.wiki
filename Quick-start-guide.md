# Quick start guide

This guide will help you set up and start using ARIA quickly. Running ARIA requires an active [Ecoinvent license](https://ecoinvent.org/licenses/) and an [OpenAI API key](https://platform.openai.com/account/api-keys). Go to **[Purchasing OpenAI API Credits](Purchasing-OpenAI-API-credits)** to learn more about how to set this up.

---

## 1️⃣ Setting Up Credentials

Before running ARIA, you need to create a `credentials.py` file on your local machine. This file is **not** included in the repository for security reasons, so you must create it manually.

### **Steps to Create `credentials.py`**
1. Navigate to the ARIA project folder:
   ```bash
   cd path/to/aria
   ```

2. Create a new file named `credentials.py`:
   ```bash
   touch credentials.py
   ```

3. Open `credentials.py` with a text editor of your choice:
   ```bash
   nano credentials.py
   ```
   *(Or use `vim`, `code` for VS Code, or any preferred editor.)*

4. Add the following content, replacing the placeholder values with your actual credentials:
   ```python
   # credentials.py

   ECOINVENT_USERNAME = 'your_ecoinvent_username'
   ECOINVENT_PASSWORD = 'your_ecoinvent_password'
   OPENAI_API_KEY = 'your_openai_api_key'
   ```

5. Save and close the file.

---

## 2️⃣ Securing Your Credentials

Since `credentials.py` contains sensitive information, you should ensure it is not accidentally uploaded.

### **Steps to Prevent Accidental Uploads**
- Add `credentials.py` to your `.gitignore` file:
  ```bash
  echo "credentials.py" >> .gitignore
  ```
- Verify that the file is ignored by running:
  ```bash
  git status
  ```
  The `credentials.py` file should not appear in the list of tracked files.

---

✅ Now that your credentials are set up and secured, you're ready to proceed with **[Installing ARIA](Installation-steps)**! 🚀

