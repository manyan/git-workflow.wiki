Take [FC back-end](https://github.com/Skyscanner/connect-backend) as an example:

## Local git setup
1. Click **Fork** at the right top corner of your [upstream](https://github.com/Skyscanner/connect-backend)
2. Git will auto redirect you back to your own github repo, use below command to clone your fork into your local Mac/PC: <br>
`$git clone git@github.com:manyan/connect-backend.git`
3. Verify your remote, you should see one remote named origin as below:
   ```
   $git remote -v
   origin	git@github.com:manyan/connect-backend.git (fetch)
   origin	git@github.com:manyan/connect-backend.git (push)
   ```

4. Verify your branch: your will be at the master branch of your own origin
   ```
   $git branch
   * master
   ````
5.  Add remote upstream <br>
   ```
   git remote add upstream git@github.com:Skyscanner/connect-backend.git
   ```
6.  Verify your remotes: now you should see 2 remotes, **origin** pointing to your **OWN** git repo, and **upstream** pointing to the one from which we release our code: <br>
   ```
   $git remote -v

   origin	git@github.com:manyan/connect-backend.git (fetch)
   origin	git@github.com:manyan/connect-backend.git (push)
   upstream	https://github.com/Skyscanner/connect-backend (fetch)
   upstream	https://github.com/Skyscanner/connect-backend (push)
   ```

7. Note: origin is for read/write, but upstream is for **READ-ONLY**, you can git pull upstream, but **NEVER** git push upstream. Now you are done with git setup


## Jira workflow: Assume you are assigned to JIRA: PE-1234
1. Pull from upstream: `$git pull upstream`
2. Make sure you are at your local master branch by: <br>
   ```
   $git branch -vv

   * master 814b005 [origin/master] read me
   ```
3. Rebase your origin/master to the latest upstream/master by: <br>
   `$git rebase`
4. Create a **local** branch for PE-1234: <br>
   `$git checkout -b  PE-1234`
5. Work on you chagen against your local branch PE-1234
6. make as many commits as your want to your local branch till its completed <br>
    ```
    vi README, add hello<br>
    $git commit -am 'hello'
    vi README, add world
    $git commit -am 'world'
    ```
7. squash your local commit 
   ```
   $git rebase -i HEAD~2
   ```
