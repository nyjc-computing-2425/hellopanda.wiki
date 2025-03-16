## Commit Workflow

1. **Clone the Repository**  
   - **URL**: [https://github.com/nyjc-computing-2425/hellopanda.git](https://github.com/nyjc-computing-2425/hellopanda.git)  
   - Use **VSCode** or **Replit** to work on the project.  

   ### Using Replit:
   - Go to [Replit](https://replit.com/).  
   - Click on **"Create Repl"**, then select **"Import from GitHub"**.  
   - Paste the repository URL and import it.  
   - Enable **Version Control** from the **Tools** panel to manage commits.  

2. **Commit and push any changes to a separate branch**  
   - Name the branch `issue-XXX`, where `XXX` is the issue number.  
   - If an issue doesn't exist for the task you are working on, **create one first**. This facilitates discussion and pull request tagging.  
   - The issue page has a link to "**Create a branch for this issue**", use it.  

3. **Make a pull request to `frontend` or `backend` depending on the nature of the change:**  
   - **For frontend edits** (e.g., `.html` files, `.txt`/`.json` files):  
     - **Branch Name**: `issue-XXX`  
     - **Target Branch**: `frontend`  
   - **For development edits** (e.g., `main.py`):  
     - **Branch Name**: `issue-XXX`  
     - **Target Branch**: `backend`  

4. **Do not** make pull requests directly to `main`.  
   - All changes should go through `frontend` or `backend`, and then be merged into `main`.  
