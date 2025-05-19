### Access Tokens
**Make sure you have setup an access token for general use or for use on the SMCE**

Additional documentation:
https://cli.github.com/manual/gh_auth_login
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens

There are various ways you can authenticate and develop github code and security access on the SMCE, but one suggested approach:

1. Create a fine-grained token for use with the github CLI <br>
Visit the PAT section of your github account
https://github.com/settings/personal-access-tokens

Follow the steps to generate a new token

2. Create a new directory on the SMCE that will contain your new token(s) <br>

```
mkdir -p ~/.github_tokens
```

3. And then make a new file that contains your new token, e.g.
```
touch ~/.github_tokens/airborne_smce_general.txt
```

4. Paste your new token into this file and save the file

5. Run gh auth to register your credentials, e.g.

```
gh auth login --with-token < .github_tokens/airborne_smce_general.txt
```


<br>
<br>


### Global Git Variables
**Setup your git global variables**

Additional documentation:  
https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration


1. Setup your global environment variables

**Your github username, e.g.**
```
git config --global user.name "John Doe"
```

`git config --global user.name "serbinsh"`

**Your email, e.g.** 
```
git config --global user.email johndoe@example.com
```

`git config --global user.email shawn.p.serbin@nasa.gov`

2. Review your settings
```
git config --list
```

e.g. 

```
sserbin@jupyter-sserbin:~/Github$ git config --list
user.name=serbinsh
user.email=shawn.p.serbin@nasa.gov
```
