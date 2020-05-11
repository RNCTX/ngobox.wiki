The includes/main.yml is the primary script that runs this server installation and it presumes you are logging into a server with an account named "ubuntu" that can sudo without a password.  This is the default configuration of EC2 instances on AWS.

If you do log in with a password rather than a public key, and/or you do require a sudo password...

# Modify the includes/main.yml

You'll notice at the top it has the following lines...

`#ansible_ssh_pass: mypassword`

`#ansible_become_pass: mypassword`

You can uncomment (remove the #) and set these values if you need to.  `ansible_ssh_pass` is the password required for initial login to your server. `ansible_become_pass` is the password required to use sudo.  So if enabled, they might read...

`ansible_ssh_pass: asdf1234`

`ansible_become_pass: asdf1234`


You'll also see the line...

`remote_user: ubuntu`

This is the default on AWS.  If you log in to your server as a different user, simply change this value and save.