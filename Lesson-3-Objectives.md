# Hands on exercise 1

1. Create new Cloud9 environment  
   * Login to AWS Console
   * Open Cloud9 Service page
   * Click on Create Environment button.

2. Create new directory under environment root folder.

   This can be done from the command line or through UI. Use https://github.com/poctob/TTC_MEAN/wiki/Command-Line-Cheat-Sheet-(Linux) to get needed commands to get this done through the command line.

2. Create new encryption keys for your instance.
   * `ssh-keygen -t rsa -C "<your email address>"` 
3. Add your public encryption key to your repository.
   * `cat /home/ec2-user/.ssh/id_rsa.pub`
   * Copy your key
   * Save it under Settings->Deploy Keys under your repository in github.

3. Clone your repository to the new directory.
   * Navigate to your new directory using the command line.
   * `git clone <ssh repository URL>`
4. Switch to the "develop" branch.
   * `git checkout develop`
5. Upgrade Node to latest stable.
   * `nvm install 10`
6. Add new directory and install Express using Express Generator.
   * `mkdir Express3 && cd Express3`
   * `npm install express-generator -g`
   * `express`
7. Restore NPM packages and verify that you can access "/" end point.
   * `npm install`
   * `node bin/www`
   * Click Preview
8. Add new GET end point named "tasks".
   * Add new controller under routes folder.
   * Add new Jade view under views folder.
   * Modify app.js to use your new controller.
9. Verify that you can access new end point without errors.

# Exercise 1 bonus

1. Create new directory under environment root folder.
2. Install Warrior JS following instructions here: https://github.com/olistic/warriorjs
3. Complete first level.