# Exercise A: Create and Activate a Python Virtual Environment on Windows

## What you will do

You will create an isolated Python workspace called a virtual environment, activate it, and install one package inside it. A virtual environment keeps the packages for one project separate from every other project on your computer.

## Prerequisites

Before you start, make sure you have:

- **A Windows 10 or Windows 11 computer.**
- **Python 3.8 or later installed.** To check, see Step 3. If Python is missing, download it from python.org and run the installer. On the first installer screen, tick the box **Add python.exe to PATH** before you click Install Now.
- **Windows PowerShell.** It is already installed on Windows 10 and 11.
- **An internet connection**, so you can download a package.
- **A folder where you can create files**, such as your Documents folder.
- **About 10 minutes.**

## Procedure

1. Click the Start button and type `PowerShell`.
   *Result: Windows PowerShell appears at the top of the search results.*

2. Press Enter to open it.
   *Result: A blue window opens with a blinking cursor after a prompt such as `PS C:\Users\YourName>`.*

> **Screenshot 1:** The PowerShell window immediately after Step 2. The prompt line `PS C:\Users\YourName>` is highlighted with a red box, and a callout reads "This is the prompt. You type commands here."

3. Type `python --version` and press Enter.
   *Result: PowerShell prints a version number such as `Python 3.12.1`. If it prints an error or opens the Microsoft Store, see Troubleshooting Note 2.*

4. Type `cd Documents` and press Enter.
   *Result: The prompt changes to end with `Documents`, such as `PS C:\Users\YourName\Documents>`.*

5. Type `mkdir my_project` and press Enter.
   *Result: PowerShell prints a short table showing a new folder named `my_project`.*

6. Type `cd my_project` and press Enter.
   *Result: The prompt now ends with `my_project`, showing you are inside the new folder.*

7. Type `python -m venv venv` and press Enter.
   *Result: After a few seconds, the prompt returns with no message. A new folder named `venv` now exists inside `my_project`.*

8. Type `dir` and press Enter.
   *Result: The list of files includes a folder named `venv`.*

9. Type `venv\Scripts\Activate.ps1` and press Enter.
   *Result: `(venv)` appears at the start of your prompt. If you see a red error message instead, see Troubleshooting Note 1.*

> **Screenshot 2:** The PowerShell window after Step 9. The `(venv)` prefix at the start of the prompt is highlighted with a red box, and a callout reads "This confirms the environment is active." The command you typed appears on the line above the prompt.

10. Type `pip install requests` and press Enter.
    *Result: PowerShell prints download messages and ends with `Successfully installed requests-` followed by a version number.*

11. Type `pip list` and press Enter.
    *Result: A table of installed packages appears, and `requests` is in the list.*

12. Type `deactivate` and press Enter.
    *Result: `(venv)` disappears from the start of your prompt. Your virtual environment still exists and can be activated again.*

## Troubleshooting

### Note 1: "running scripts is disabled on this system" (most common)

**Where it happens:** Step 9.

**Cause:** PowerShell blocks scripts by default, including the one that activates your environment.

**Fix:**

1. Type `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` and press Enter.
2. Type `Y` and press Enter to confirm.
3. Repeat Step 9.

### Note 2: `python` is not recognised, or the Microsoft Store opens

**Where it happens:** Step 3.

**Cause:** Python is not installed, or it was installed without the **Add python.exe to PATH** option.

**Fix:** Run the Python installer from python.org again, choose **Modify** or reinstall, and tick **Add python.exe to PATH**. Close PowerShell, open it again, and repeat Step 3.

---

## Design notes for peer critique

- Every step has one action and a stated result.
- The procedure is Windows-only, so no step contains OS branches and the numbering is the same for every reader.
- Opening PowerShell is split into two steps (search, then open), so each step has one action.
- Check whether you would add a third screenshot for the `pip list` output in Step 11.
