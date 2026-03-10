# <p align="center">E_Commerce Platform Deployment With Git, Linux & AWS

### <u>Introduction</u>
I have been assigned to develope an e-commerce website for a new onbline marketplace named "MarketPeak." This plaftorm will feature product listings,m a shopping card, and user authentication. My ojjective is to utilize Git for version control, develop the platform in a linux environment, and deploy it on an AWS EC2 instance. 

#### <u>Implementing Version Control with Git</u>
I will begin by creating a directory named "MarketPeak_Ecommerce."

![Making_Dir](IMG/Making_Dir.png)

I will then Obtain and prepare the E-Commerce Website template. The template was downloaded from a free HTML Template website and extracted into my MarketPeak directory.

![Template](IMG/Website_Template.png)

#### <u>Stage and Commit the Template to Git</U>
I will add the website files to my Git repository. Using the "git add ." & "git commit -m" command.

![Stage_Commit](IMG/Stage_Commit_Template.png)

I am also tasked with setting my Git Global configuration with my username and email, however due to my past projects this criteria is already met as you can see using the -list configuaration command.

![User_Email](IMG/Git_User_And_Email.png)

#### <u>Push the code to my Github Repository</u>
After initialising my Git repository and adding my e-commerce website template, the next step is to push my code to a remote repository on GitHub. This step is crucial for version control and collaboration.

![Repo_Creation](IMG/Repo_creation.png)

Once the remote repo has been created the next step is to link my local repo to my GitHub: In my terminal within my project directory, i've added the remote repository URL to my local repository configuration.

![Pushing_Code](IMG/Pushing_To_Remote.png)

### </u>AWS Deployment</u>
To deploy my "MarketPeak_Ecommerce" platform, i will need to start by setting up an Amazon EC2 instance. This will be done via the AWS management console.

![EC2_Instance](IMG/EC2_Instance_Setup.png)

The next plan is to genereate an SSH keypair using the ssh-keygen command.

![Key_Pair](IMG/Key_Pair_Generation.png)

The next step is to add the SSH key that i acquired from my instance to my remote github repo.

![Repo_SSH](IMG/Add_SSH_GitHub.png)

Next i will be using the SSH clone URL to clone the repository.

![Repo_clone](IMG/Cloning_Repo.png)

### <u>Install a Web Server on EC2</u>
The next part of my project requires me to install Apache HTTP Server which is a widely used web server that serves HTML files and content over the internet.

![Apache_Install](IMG/Apache_Installation.png)

Next will be to start Apache and enable it using the "sudo systemctl start/enable apache2" command. This tells linux to start the web server and ensure it automatically starts on server boot.

![Apache_Start](IMG/Starting_and_Enabling_Apache.png)

### <u>Configuring Apache for Website:</u>

To serve the website from the EC2 instance, i will configure apache to point to the directory on my ubuntu server where the website code files are stored.

![Apache_Web_Config](IMG/Apache_Web_Config.png)

When i first installed Apache on my Linux system, the installation process automatically creates a directory. It's designated as teh default document root in Apache's configuration, meaning that Apache is set up to serve web files such as HTML, CSS and Javascript files. located in this directory to visitors of your website.

![Reload_Apache](IMG/Reload_Apache.png)

### <u>Accessing Website from Browser</u>

Now that Apache has been configured and website files are in place. MarketPeak Ecommerce platform is now live on the internet.

![Accessing_Website](IMG/Accessing_Website.png)


### <u>Continuous Integration and Deployment Workflow</u>

To ensure a smooth workflow for developing, testing, and deploying my e-commerce platform, i'll follow this structured approach. It covers making changes in a development enviornment, utilizing version control with Git, and deploying updates to my production server on AWS.

#### <b>Step 1:</b> Develpping New Features and Fixes.

- Create a development Branch: I will begin my development work by creating a sepearate branch, This isolats new features and bug fixes from the stable version of my website.

![Branching_For_Development](IMG/Switching_Branch.png)


#### <b>Step 2:</b> Version Control with Git

Next i will stage my changes: After making my changes, i will add them to the staging area in Git. This prepares the changes for a commit.

![Staging_Change](image.png)

Next i will commit my changes by securing saving my changes in the Git repository with a commit. including a descriptive message about the updates.

![Change_Commits](image-1.png)

Next i will push my changes to GitHub by uploading my developmental branch with the new changes to GitHub. This enables collaboration and version tracking.

![Git_Push](image-2.png)

#### <b>Step 3:</b> Pull Requests and Merging to the Main branch

- Create a pull request (PR) on GitHub, create a pull request to merge the development branch into the main branch. This process is crucial for code review and maintaining code quality.

- Review and Merge the PR: Review the changes for any potential issues. Once satified, merge the pull request into the main branch, incorporating the new features or fixes into the production codebase.


![Merging_Branches](IMG/Merging_Branches.png)

- Push the Merged Changes to GitHub and ensure that my local main branch, now containing the updates, is pushed to the remote repository on GitHub.

![Pushing_Changes](IMG/Push_Changes.png)

#### <b>Step 4:</b> Deploying Updates to the Production Server

I will pull the latest changes on the server SSH into my AWS EC2 isntance where the production website is hosted. I will Navigate to the websites directory and pull the latest changes from the main branch.

![Git_Pull_Origin](image.png)

#### <b>Step 5:</b> Testing the New Changes

- Access the WEbsite: Open a web browser and navigate to the public IP address of your EC2 instance. Test the new features or fixes to ensure they work as expected in the live environment.

![Testing_Changes](image.png)




