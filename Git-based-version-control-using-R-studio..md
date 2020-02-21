# Github integration fails for new R studio installations

Essentially R is unable to recognise github credentials on the repository you downloaded from my page and hence can't push changes to github. 

Following steps need to taken to introduce the system to git after installation. 

1. Open the `.Rproj` file related to the project we are working on. 
2. Navigate to `terminal` window
3. Type `git config --global user.name 'Jane Doe'`
     * `'Jane Doe'` should be replaced by `'Somak Chowdhury'`
4. This is followed by letting git know the email Id used for github
`git config --global user.email 'jane@example.com'` 
     * Replace 'jane@example.com' with your email address.
5.  Now to check if everything worked type in `git config --global --list`

If done correctly you should be able to see your user name and email updated

You can also do this from within R using these commands
* `install.packages("usethis")`
* `library(usethis)`
* `use_git_config(user.name = "Jane Doe", user.email = "jane@example.org")`
*  check in the terminal if this worked.

## Step by Step to reconfigure.

- Go to github.com and copy the repository address using the clone or download button. 
- Return to R studio and then use File>New Project...
- Create a new project with version control 
- Add the Repository URL. The repo name appears automatic. Subsequently use browse button to redirect to the folder where you want the repo. Don't forget to click on `open in new session` checkbox.
- This will open a new R project where you should have access your repository and can push changes. 
- To test this we copy the edited script `.Rmd` file into the scripts subfolder. 
- This should result in an alteration that is recorded in the `git` window of Rstudio following which you should be able to commit the change and push it. 