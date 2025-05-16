Additional documentation:  https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration

1. Setup your global environment variables

# Your github username, e.g. 
```
git config --global user.name "John Doe"
```

`git config --global user.name "serbinsh"`

# Your email, e.g. 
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
