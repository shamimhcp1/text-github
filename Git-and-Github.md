Open a GitHub Account  
Create New Repository

# **Git Terms:** 

Working Directory  
Local Repository  
Remote Repo

\*Conversational Commit Message

# **Git Global Commands (এই গুলো Git Bash Command)**

git config \--list → check git configuration  
git config \--global user.name “*user\_name*” → set username in local machine  
git config \--global user.email “email” → set email in local machine  
pwd → shows present working directory  
touch *file\_name* → shows present working directory  
git status → check git status  
ls → show files, folders insider the directory   
ls \-a → show all (including hidden) files, folders insider the directory   
git add file\_name → tell git to track the specific *file*  
git add \--all → tell git to track all folders and subfolders from the root to core  
git add . → tell git to track all folders and subfolders of current directory (similar to above one)  
git log → shows the log of git commits  
git log \--oneline → shows shorter logs   
git reset \--hard commit\_id → undo specific commit   
git reflog → view total logs including reset and others  
git rm *file\_name* → shows all the available branches 

# **Branching Concepts:**

git branch \--list → shows all the available branches   
git branch dev/add-heading-text → create a branch here *dev/add-heading-text* is a naming convention.  
git switch dev/add-heading-text → এই ব্রাঞ্চে switch হয়ে যাবে।   
git merge  dev/add-heading-text → এখানে আমরা আগে main/master ব্রাঞ্চে গিয়ে তারপর সেখান থেকে dev/add-heading-text এই changes গুলোকে main branch এ টেনে আনছি। এই সময়ে git reflog করলে এমন দেখাবেঃ  
![][image1]  
এখানে কিন্তু কমা দিয়ে বুঝিয়ে দেয়া হচ্ছে যে কোন branch এর সাথে merge টা করা হয়েছে। 

git branch \-d *branch\_name* → *branch\_name* নামের ব্রাঞ্চটা ডিলিট করার জন্য ব্যবহৃত হয়। তবে,  ছোট হাতের d দিয়ে করলে warning পাবো   
git branch \-D *branch\_name* → বড় হাতের D দিয়ে করলে warning ছাড়াই branch টা delete হয়ে যাবে। (unsafe)  
git branch \-m *branch\_name* → modify (change) branch name. আর এটা করতে হলে যে ব্রাঞ্চের নাম চেইঞ্জ করবো আগে ঐ ব্রাঞ্চে switch করে নিতে হবে। 

যদি এমন হয়, commit না করেই আমরা চাই এক branch থেকে অন্য একটা ব্রাঞ্চে move করতে। কিন্তু আমরা আমাদের Work In Progress (WIP) কে পরে ব্যবহার করতে চাই, সেক্ষেত্রে আমরা stash করি।   
stash করা মানে হচ্ছে, সেটা local directory সাময়িকভাবে রাখা বা বলা যেতে পারে temp আকারে রাখা। পরে সেখান থেকে আমরা সেটাকে commit করে নিতে পারি।   
git stash → for creating stash on the current directory of the WIP.  
git stash \--list → for listing the stashes.  
git stash show \-p → shows what was stashed  
git stash pop → grab the latest shash from the list   
git stash apply *stash\_id* →  grab the latest shash from the list

**Copy a previous branch to a new branch:**   
প্রথমে যে branch কে copy করতে চাই ঐ brach এ যেতে হবে। এরপর সেখানে থাকা অবস্থায়ঃ   
git checkout \-b *branch\_name* → copy a previous branch to a new branch   
e.g: git checkout \-b 3.20 → এখন   
**gitignore**  
কোন একটি file কে ট্রাক না করারা জন্য এই ফাইলের মাঝে ঐ ফাইলের নাম লিখে দিলেই সেটা করবে। অর্থাৎ git আর সেই ফাইলকে ট্রাক করবে না। 

🔴 কিন্তু যদি আমরা কোন ফাইলকে একবার commit করেই ফেলি, কিন্তু এরপরে গিয়ে আমরা চাইলাম যে সেটাকে ignore করতে, সেক্ষেত্রে হবেঃ   
git rm \--cached *file\_or\_folder\_name* → removes the file or folder from the current tracking system but will keep it in the working directory. অর্থাৎ ফাইলটাকে git পুরোপুরি delete করে দেবে না, কিন্তু সেটাকে আর track করবে না। 

git rm \--cached *file\_or\_folder\_name* → removes the file or folder  
git diff *file\_or\_folder\_name* → show the changes between commits  
git pull → pulls the latest changes from the remote Repo. এখানে মনে রাখতে হবে, Remote যে ব্রাঞ্চে changes করা হয়েছে, locally ও সেই ব্রাঞ্চে গিয়েই pull request টা করতে হবে। 

# **Forking:**

Upstream → যে account থেকে fork করা হয়। upstream মনে রাখার জন্য ধরে নিবো আমরা ঐ repo account থেকে আমাদের account এ code ঝরে ঝরে আমাদের account এ এসে পড়ছে। 😶  
Forked Account → আমার নিজের account / যে account  এ ফোর্ক করা হয়েছে।   
![][image2]	

# **Cloning a Repo:**

* HTTPS Process: github এ গিয়ে সেখান থেকে https এর URL টা কপি করে নিয়ে এসে git clone *https\_url* এই command দিয়ে দিলেই হয়ে যাবে।   
* SSH Process: github এ গিয়ে সেখান থেকে 

 

# **🔴 How to maintain 2 origins at the same time:**

git init  
git add .  
git commit \-m "First commit"  
git branch \-M main  
git remote add vercel YOUR\_PERSONAL\_ACCOUNT\_REPOSITORY\_URL  
git remote add lwscode LWS\_CLASSROOM\_REPOSITORY\_URL  
git remote (optional. for checking repositories)  
git push vercel main  
git push lwscode main

Command Line Commands:

cd \= change directory  
cd.. \= 1 folder back  
cd \[folder name\] \= 1 folder froward  
Tab button \= auto complete the tab

GitHub Commands

echo "\# my-first-repo" \>\> README.md  
git init  
git add README.md  
git commit \-m "first commit"  
git branch \-M main  
git remote add origin https://github.com/Rakibul-Hashan/my-first-repo.git  
git push \-u origin main

Step:02 Run  
  git config \--global user.email "you@example.com"  
  git config \--global user.name "Your Name"

Update a repository:  
git add .  
git commit \-m "islamic img added"   
git push 

git remote add origin https://github.com/Rakibul-Hashan/my-first-repo.git  
git branch \-M main  
git push \-u origin main

Common Mistakes related to github:

1. Using different name of the html file other than *index.html*   
2. Remote origin already exists:

git remote set-url origin \[“repo url”\]

| git remote add origin https://github.com/Rakibul-Hashan/simple-ecommerce-site-with\-auth.git |
| :---- |

এখানে, “add” এর  বদলে set-url করে দিলেই origin new repo তে সেট হয়ে যাবে। 

How to open new branch and merge them for team work:  
Link: [https://github.com/joshnh/Git-Commands](https://github.com/joshnh/Git-Commands)

Use this for checking the current branch status/ name:  
git branch

For creating a new branch, Here *image-add* is the branch name:   
git branch image-add

Use this for Create a new branch:  
git checkout \[branch name\]

Then add the repository again:  
git add .

Push it again. But here we will get an error.  
*\[fatal: The current branch image-add has no upstream branch.*  
*To push the current branch and set the remote as upstream, use*  
*\]*  
git push

To solve the error we have to use this:   
git push \--set-upstream origin image-add

Now use again   
git push

নতুন  \[branch name\] এ সব কিছু চলে গেছে। এখন এডারে merge করতে হবে। এজন্য আমদের পুনরায় *main* branch এ গিয়ে *merge* করতে হবে  
সো, এজন্য দুইটা স্টেপঃ

git checkout main  
git merge image-add

Git  এ কাজ করার জন্য কিছু Good Practice. 

1. Main branch এ কাজ করা যাবেনা, Feature branch এ কাজ করতে হবে।  
2. আগেই main branch এর কোড *pull*  করে নিতে হবে  
3. এরপর কী কী branch আছে সেগুলা দেখে নিতে হবে \[ git status \]  
4. তারপর আমাদের জন্য নিউ branch বানিয়ে সেখানে checkout করে সেখানে চলে যেতে হবে \[git checkout \-b \[branch name\] \]  
5. এর পর আমরা আমাদের ফাইলে কিছু change করে তারপর আমরা চাইলে আমাদের কোন ফাইলে করেছি সেটা দেখতে পারবো  git status দিয়ে.  তারপর আগের মতই git add . এরপর git commit \-m ”message” —-----\> git push দিতে হবে।  
6. এরপর আবার main branch এ নিতে চাইলে আবারও সেই একই ভাবে,   
   বর্তমান branch → main branch → আগের মত *merge* করতে হবে।  
   

Git Conflict:  
যখন একই change দুইটা branch থেকে আসবে এবং  git merge করার সময় conflict হবে তখন সেখানে অপশন পাওয়া যাবে। সেটা দেখে ডিসিশন নিতে হবে যে, কোনটা আমরা রাখতে চাই।

Transfer Private repo to Public  
git clone \--bare \<repo.link\>  
git push \--mirror \<public.repo.link\>  
git remote \-v   
git remote set-url origin \<public.repo.link\>

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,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>