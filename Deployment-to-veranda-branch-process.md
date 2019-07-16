Example: How to do a an update to ALBWAF in ecosystem:
------

We have two accounts in AWS. Each account is configured with a `universe` name, and an `ecosystem` name.  You will need these names for some of the commands.
#### veranda-dev account
- universe name: `dev-universe`
- ecosystem name: `verandadev`
#### veranda-prod account
- universe name: `prod-universe`
- ecosystem name: `verandaprod`

- First, make sure you are on the veranda-delpoyment branch and are up to date.
     - `git fetch`
     - `git pull origin master`

- Then, run this command in order to create a virtual environment:
     - `source venv/bin/activate`

- Next, make sure you are in the aws directory and cd into it:
     - `cd .aws`

- In order to access the AWS account using the CLI, you must have the proper credential files in order to see if you have the proper permissions. Copy the proper file into the  file names "credential" because this is the file the AWS CLI will be looking for:
     - `cp credentials_veranda_dev credentials`

- Last, cd into the proper directory and run the update (--albwaf tells you which update to run):
     - `cd Git/WideChat/veranda-deployment`
     - `./stack ecosystem -e verandadev -u dev-universe --albwaf`