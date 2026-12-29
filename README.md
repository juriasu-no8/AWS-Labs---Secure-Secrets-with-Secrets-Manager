<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Secure Secrets with Secrets Manager

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-secretsmanager)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---

# Executive Summary

Login keys written directly into application code can be stolen by anyone who sees that code, putting data at risk and running up unexpected cloud costs. This training project demonstrated the problem using a small web app that lists AWS storage buckets, with its AWS keys saved in the code.

GitHub blocked the upload of the insecure version. I moved the keys into AWS Secrets Manager, an encrypted vault, and updated the app to retrieve them only when it runs. I then removed the old keys from the project's Git history, because deleting them from the latest version alone would have left them visible in earlier ones.

The final code uploaded without being blocked, and checks of the file and commit history found no remaining keys. For a live system, I would also replace any exposed key immediately, use temporary role-based access instead of long-lived keys, and scan code for secrets before every upload.

Tools: AWS Secrets Manager, IAM, S3, Python (FastAPI, Boto3), Git, GitHub secret scanning


---

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_r7s8t9u0)

---

## Introducing Today's Project!

In this project, I will demonstrate how to securely manage application credentials using AWS Secrets Manager. I’m doing this project to learn the difference between insecure practices like hardcoding AWS credentials directly into codeand secure practices, such as storing secrets in a managed service that encrypts and controls access. By walking through this step-by-step process, I’ll see firsthand why it’s unsafe to leave secrets in source code, what happens when such code is pushed to GitHub, and how to properly fix it.

The goal is to take a simple web app that lists S3 buckets, first hardcode the credentials to understand the risks, then migrate the credentials into AWS Secrets Manager, update the app to retrieve them securely, and finally clean up the repository history so no secrets remain exposed. This hands-on project will give me both technical skills and security awareness, which are critical for professional software development and cloud engineering.

### Tools and concepts

In this project, I learned how to securely manage sensitive information using AWS Secrets Manager instead of hardcoding credentials, and how to interact with AWS S3 buckets programmatically through a web app. I also gained hands-on experience with FastAPI for building a simple backend, Uvicorn as the ASGI server, and Boto3 as the AWS SDK for Python. On the version control side, I learned about GitHub secret scanning, how it protects repositories by blocking exposed credentials, and how to use git rebase -i to rewrite commit history to remove sensitive data. These concepts reinforced both secure coding practices and proper Git workflows for safe collaboration.

### Project reflection

It took me several hours spread across a couple of days to complete this project. I spent time setting up AWS services like IAM, S3, and Secrets Manager, updating the web app code, troubleshooting errors, and learning how to properly remove hardcoded credentials from the Git history. A good portion of the time was also spent understanding GitHub’s secret scanning and resolving issues like merge conflicts during rebasing. Overall, it was a detailed process that balanced both learning and hands-on practice.

I did this project today to strengthen my hands-on skills in cloud security, Git, and AWS services, particularly around managing secrets properly. My goal was to understand how credentials should be stored securely, how GitHub protects repositories through secret scanning, and how to resolve issues like exposed keys in commit history. The project met my goals because I not only learned how to use AWS Secrets Manager in place of hardcoded credentials but also practiced Git operations like rebasing and handling merge conflicts, which are crucial skills for real-world development and security workflows.

---

## Hardcoding credentials

Exposing credentials like AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY directly in code is dangerous because:

Anyone can steal them – If pushed to GitHub or shared, bots and attackers can grab the keys within minutes and impersonate you in AWS.

They grant access to your AWS account – Depending on permissions, attackers could delete resources, steal sensitive data, or spin up expensive resources for crypto-mining.

Hard to rotate/manage – Hard-coding means keys are scattered across codebases, making rotation or revocation difficult when compromised.

Breaks security best practices – Secrets don’t belong in source code; they should be injected securely at runtime.

Real consequences – Companies have lost data and money because leaked AWS keys were abused.

In my config.py file, I put example AWS access keys (the AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, and AWS_REGION values provided in the setup instructions).

I used these placeholder credentials because:

They are safe to share since they’re fake, not real AWS credentials.

They let me understand how the application is supposed to work without exposing my actual AWS account.

The exercise is focused on learning how credentials connect my FastAPI app to AWS, not on using live resources.

If I wanted the web app to actually display my S3 buckets, I would replace the example keys with real credentials from my AWS account (or better, load them securely through environment variables or IAM roles).

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_j2k3l4m5)

---

## Using my own AWS credentials

As an extension for this project, I also decided to... to set up my virtual environment, I installed...In this project, we installed three main Python packages. FastAPI is the web framework that allows us to build the API and define routes like / and /buckets, while also providing automatic documentation. Uvicorn is the server that runs the FastAPI app locally, handling HTTP requests efficiently and automatically reloading the app when we make changes. Boto3 is the AWS SDK for Python, which enables our app to securely communicate with AWS services; in this project, it is specifically used to list the S3 buckets associated with our account. Together, these packages provide the functionality needed to build, run, and connect the web application to AWS services.

{"error":"An error occurred (InvalidAccessKeyId)..."} 

This means that the AWS Access Key ID in config.py is not valid.

In other words, my web app is running correctly, but it cannot access in my AWS account because it’s using placeholder (fake) credentials instead of real ones. AWS is rejecting the request since it doesn’t recognize the key.

I updated my config.py file using notepad. First, I stopped the running web app in the terminal by pressing Ctrl + C. Then, I opened config.py in notepad and replaced the placeholder credentials with my real AWS credentials. I deleted the fake AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY and pasted the Access Key ID and Secret Access Key I generated from the IAM console. I also updated the AWS_REGION to match the region where my S3 buckets are located, for example, ap-southeast-2. After making these changes, I saved the file in notepad. Now, config.py contains my real AWS credentials and region, which allow the web app to authenticate with AWS and access my S3 buckets. I made sure to keep this file private and not share it, since anyone with these keys could access my AWS account.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_wghjteykut)

---

## Pushing Insecure Code to GitHub

I forked the original repository instead of just cloning it because forking creates a copy of the project in our own GitHub account, which allows us to push changes back online and showcase our version of the web app publicly. Cloning, on the other hand, only creates a private local copy on our computer, which isn’t visible to others unless we manually create and connect it to a new repository. Since the goal of this step is to simulate uploading our code (with credentials) to GitHub and test GitHub’s secret scanning feature, forking was the right choice because it keeps everything online and visible in our own GitHub space.

I configured my Git identity with git config --global user.name "juriasu-no8" and git config --global user.email "jhulz.727@gmail.com" so my commits are tagged with my username and email. I then added my forked GitHub repository as a remote using git remote add origin https://github.com/juriasu-no8/<repo-name>.git and verified it with git remote -v. After staging all my project files with git add ., I committed them using git commit -m "Initial commit: add project files", creating a snapshot of my work with a message. Finally, I pushed the changes to GitHub with git push -u origin main, which uploaded my commits to the main branch of my remote repository and linked it to my local branch so future pushes only require git push.

GitHub likely blocked my push because of one of several reasons, even though I intended to share my code publicly. The most common issue is repository permissions—if I tried pushing directly to the original repository instead of my fork, GitHub would block it since I don’t have write access. Another possibility is authentication issues, such as GitHub not being able to verify my account through HTTPS or SSH. Branch protection rules could also prevent direct pushes to the main branch, requiring a pull request instead. In some cases, GitHub may temporarily restrict pushes due to flagged repositories or forking limits. In my situation, the most likely reason is that I was pushing to the original repository rather than my own fork, since GitHub only allows me to push to repositories I own or fork under my username.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_o2p3q4r5)

---

## Secrets Manager

AWS Secrets Manager is a fully managed service that helps you securely store, manage, and access sensitive information such as API keys, database credentials, and other secrets. It acts like a digital vault: your secrets are encrypted at rest and in transit, and access is controlled through IAM policies. Secrets Manager also provides features like automatic secret rotation and auditing, which enhance security and compliance.

In my project, we’re using Secrets Manager to store my AWS credentials instead of hardcoding them in config.py. This allows my application to retrieve the credentials programmatically at runtime, keeping them safe from exposure (for example, if the code is pushed to GitHub). By using Secrets Manager, I centralize secret management, improve security, and reduce the risk of accidentally leaking sensitive information.

Secret rotation is the process of automatically changing your secrets on a regular schedule. It’s a security best practice because it limits the time a compromised secret can be used, reducing the risk of unauthorized access. AWS Secrets Manager can handle automatic rotation for supported services, like databases, or you can configure custom rotation for other types of secrets.

You should use secret rotation for high-risk credentials, such as database passwords, privileged API keys, or service account credentials, because if these are compromised, attackers could access sensitive systems or data. Rotation helps minimize the potential damage by regularly updating the credentials. However, you might skip rotation for secrets that don’t support automated updates, hardware security tokens, or legacy systems where changing credentials could cause downtime.

ChatGPT said:

AWS Secrets Manager helps developers integrate securely with their applications by providing a central, programmatic way to access sensitive information without hardcoding credentials in code. Developers can store secrets—like API keys, database passwords, or AWS credentials—in Secrets Manager, and then retrieve them at runtime using the AWS SDKs or APIs.

This integration allows applications to:

Fetch secrets dynamically when needed, reducing the risk of accidental exposure.

Automatically rotate secrets without changing code, improving security.

Enforce access control through IAM policies, so only authorized services or users can retrieve secrets.

Audit and monitor usage of secrets for compliance and security tracking.

In short, Secrets Manager provides a secure, centralized, and automated method for applications to manage sensitive information, letting developers focus on building functionality instead of managing credentials manually

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_h2i3j4k5)

---

## Updating the web app code

I updated my config.py file to retrieve credentials from Secrets Manager by replacing the hardcoded AWS keys with the sample Python code provided by AWS. First, I imported the necessary libraries: boto3 to interact with AWS services and ClientError from botocore.exceptions to handle any potential errors when accessing the secret. Then, I defined a get_secret() function that specifies the name of my secret ("aws-access-key") and the AWS region where Secrets Manager is located ("ap-southeast-2"). Inside the function, I created a boto3 session and a Secrets Manager client, then used a try...except block to safely retrieve the secret. Finally, the function returns the secret values, which I store in variables for use in my application, allowing my code to access AWS credentials securely at runtime without hardcoding them.

The new code in config.py takes the secret retrieved from AWS Secrets Manager and parses it into usable variables for your application. Here’s exactly what happens:

Calls get_secret() – This function connects to Secrets Manager and fetches the secret as a JSON string.

Parses the JSON – Using json.loads(), the code converts the JSON string into a Python dictionary so the keys and values can be accessed.

Extracts individual credentials – The code assigns:

AWS_ACCESS_KEY_ID ← value of "AWS_ACCESS_KEY_ID" from the secret

AWS_SECRET_ACCESS_KEY ← value of "AWS_SECRET_ACCESS_KEY"

AWS_REGION ← value of "AWS_REGION" if present, or defaults to "ap-southeast-2"

Makes credentials accessible to the application – Now app.py or any other part of your project can import these variables and use them securely, without having AWS keys hardcoded in the source code.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_v0w1x2y3)

---

## Rebasing the repository

Git rebasing is the process of reapplying commits on top of another base commit, essentially rewriting the commit history. In interactive mode (git rebase -i), it allows you to edit, remove, or reorder commits in your repository’s history. Unlike merging, which preserves all commits and adds a merge commit, rebasing creates a linear history, which can be cleaner and more controlled.

In this case, rebasing was necessary because our repository’s commit history contained hardcoded AWS credentials in an earlier commit. Simply updating config.py wasn’t enough—anyone could still look back in the commit history and see the exposed credentials. By performing an interactive rebase starting from the root (--root), we were able to edit or remove the commit that introduced the sensitive credentials, effectively removing them from the history and ensuring the repository is secure before pushing to GitHub.

I resolved the merge conflict by manually editing the config.py file to keep only the version that uses AWS Secrets Manager and removing the old hardcoded credentials along with the conflict markers (<<<<<<<, =======, >>>>>>>). The conflict happened because the commit I dropped contained the hardcoded credentials, while a later commit also modified the same file. Git wasn’t sure which version to keep, so it flagged the conflict, and I had to step in to decide the correct final version.

I verified that my hardcoded credentials were out of sight in the repository by checking the files after rebasing to confirm that config.py no longer contained any AWS keys, reviewing the commit history with git log to ensure the sensitive commit was removed, and finally running git push without GitHub blocking it for secret exposure. This confirmed that the credentials were fully erased from both the code and the commit history.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-secretsmanager_t5u6v7w8)

---
# Conclusion

This project showed me that removing a secret from code isn't the same as removing it from a project. Updating the file took one change, but the old keys stayed in the Git history until I rewrote it. Resolving the merge conflict that followed was the hardest part, and it showed me why preventing a leak is much easier than cleaning one up.

I also learned that a secrets vault solves only part of the problem. It keeps keys out of the code, but the application still needs a secure way to prove its identity to the vault, and any key that may have been exposed should be replaced, not just hidden.

My next step would be to run the app with an IAM role, which provides temporary credentials and removes the need for stored AWS keys. I would also add a secret scan before each commit, so that a mistake is caught on my own computer before it reaches GitHub.
---
