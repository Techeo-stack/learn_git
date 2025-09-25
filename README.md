# Learn Git CheckPoint

## Overview

This assignment demonstrates my understanding of the **basic Git workflow**.  
The goal is to practice creating files, initializing a repository, staging changes, committing, removing files, checking logs, and configuring Git.

As part of the task, I followed the given instructions step by step, **took screenshots for each command**, and pushed everything to this GitHub repository.  
Additionally, I included **three full screenshots** that show the overall process in one view.

---

## 📝 What I Did

I carefully followed the instructions below and documented each step with screenshots:

1. **Create a folder called `learn_git`.**  
   ![Step 1](screenshots/step1.png)

2. **Cd (change directory) into the `learn_git` folder.**  
   ![Step 2](screenshots/step2.png)

3. **Create a file called `third.txt`.**  
   ![Step 3](screenshots/step3.png)

4. **Initialize an empty Git repository with `git init`.**  
   ![Step 4](screenshots/step4.png)

5. **Add `third.txt` to the staging area.**  
   ![Step 5](screenshots/step5.png)

6. **Commit with the message "adding third.txt".**  
   ![Step 6](screenshots/step6.png)

7. **Check out the commit with `git log`.**  
   ![Step 7](screenshots/step7.png)

8. **Create another file called `fourth.txt`.**  
   ![Step 8](screenshots/step8.png)

9. **Add `fourth.txt` to the staging area.**  
   ![Step 9](screenshots/step9.png)

10. **Commit with the message "adding fourth.txt".**  
    ![Step 10](screenshots/step10.png)

11. **Remove the `third.txt` file.**  
    ![Step 11](screenshots/step11.png)

12. **Add this change to the staging area using `git add .`.**  
    ![Step 12](screenshots/step12.png)

13. **Commit with the message "removing third.txt".**  
    ![Step 13](screenshots/step13.png)

14. **Check out commits again using `git log`.**  
    ![Step 14](screenshots/step14.png)

15. **Change your global settings to `core.pager=cat`.**

    ```bash
    git config --global core.pager cat
    ```

    ![Step 15](screenshots/step15.png)

16. **List all global Git configurations on your machine.**
    ```bash
    git config --global --list
    ```
    ![Step 16](screenshots/step16.png)

---

## 📸 Full Process Screenshots

In addition to the step-by-step screenshots, I also included three **full screenshots** that summarize the complete workflow:

- ![Full Screenshot 1](screenshots/full1.png)
- ![Full Screenshot 2](screenshots/full2.png)
- ![Full Screenshot 3](screenshots/full3.png)

---

## 📂 Deliverables

- **Step-by-step screenshots** for each instruction (included in this repository).
- **Three full screenshots** showing the entire process.
- **This README file** to explain the workflow and learning outcome.

---

## ✅ Learning Outcome

By completing this assignment, I learned how to:

- Initialize and work with a Git repository.
- Add, commit, and remove files using Git.
- View commit history with `git log`.
- Configure global Git settings and verify them.
- Push changes and documentation to GitHub.

This exercise gave me hands-on practice with the **fundamentals of Git** and improved my confidence in using version control effectively.
