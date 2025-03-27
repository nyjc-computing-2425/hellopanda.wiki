

## Commit Workflow

1. **Clone the Repository**  
   - **URL**: [https://github.com/nyjc-computing-2425/hellopanda.git](https://github.com/nyjc-computing-2425/hellopanda.git)  
   - Use **VSCode** or **Replit** to work on the project.  

   **Using Replit:**  
   - Go to [Replit](https://replit.com/).  
   - Click on **"Create Repl"**, then select **"Import from GitHub"**.  
   - Paste the repository URL and import it.  
   - Enable **Version Control** from the **Tools** panel to manage commits.  

2. **Commit and push any changes to a separate branch**  
   - Name the branch `issue-XXX`, where `XXX` is the issue number.  
   - If an issue doesn't exist for the task you are working on, **create one first**. This facilitates discussion and pull request tagging.  

3. **Make a pull request to the appropriate branch depending on the nature of the change:**  
   - **For qa tests:**  
     - **Branch Name**: `issue-XXX`  
     - **Target Branch**: `qa`  
   - **For frontend edits** (e.g., `.html` files, `.css`, `.json` files):  
     - **Branch Name**: `issue-XXX`  
     - **Target Branch**: `frontend`  
   - **For backend edits** (e.g., `main.py`, API-related changes):  
     - **Branch Name**: `issue-XXX`  
     - **Target Branch**: `backend`  

4. **Merging Process**  
   - The **`qa`**, **`frontend`**, and **`backend`** branches must first be merged into the **`dev`** branch.  
   - Only after thorough review and testing, **`dev`** can be merged into **`main`**.  
   - **Only finalized, thoroughly tested, and non-buggy code should be merged into `main`** to ensure stability.  

5. **Restrictions on Direct Merges**  
   - **Pull requests to `main` are strictly prohibited.** (unless you are Kenneth or Zi Jia)  
   - All changes must go through `qa`, `frontend`, or `backend` first.  
   - These branches will then be merged into `dev`, and only **fully validated** changes will be merged into `main`.  

## Branch Hierachy
![hellopanda image](https://github.com/user-attachments/assets/449a000a-d6d1-4e10-906d-0472cf98c6b1)
