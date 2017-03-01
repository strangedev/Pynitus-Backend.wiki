### This page is not completed yet.

Some points that are missing:

-  Describe the different issue types and when to use them
-  Describe how to create issue types apart from 'bug'

***

On this page you will find some hints on how to create a new issue for this project.

If you found a bug in the pynitus software, you have to provide us some information about your setting for being able to reproduce your error.

1. **Environment**
   
   Please tell us something about your environment, especially on which **platform** (Linux, Windows, macOS) and which **platform-version** (e.g. Windows 10, Linux Debian 8.6, etc.) you are working.

   Another relevant information is the **version** of your **python interpreter** you are working on. You can receive this information by running the following code in your terminal while being in the root directory of the Pynitus-Backend:

   ```shell
~/src/Pynitus-Backend $ ./.pynitus_venv/bin/python --version
Python 3.6.0
```

  And last but not least you have to tell us the **pynitus-version** you are using. If you are using a stable release, simply tell us the full version string. Otherwise use the following command in your terminal while being in the root directory of pynitus and copy the commit hash:

   ```shell
~/src/Pynitus-Backend $ git --no-pager log -n 1 --format=%H
173c97d4e13a49b226a170c001a55e82b50998c3
``` 

2. **Description**
   
   Describe the issue and how it differs from your supposed behaviour as precise as needed, but as short as possible - developers have to read a lot during the day! ;)

3. **Steps to reproduce** [OPTIONAL for some issue types]
   
   Write a short step-by-step guide how we are able to reproduce the error in our environments.

4. **Fix** [OPTIONAL]
   
   If you are a developer and have a nice idea on how to solve the issue, don't hesitate to tell us about it!

## Template

Underneath is a small *example* how a issue could look like. This can also be used as a copy-and-paste template for a new issue:

```
**Environment**

OS-X 10.11.6, Python 3.6.0, Commit 173c97d4e13a49b226a170c001a55e82b50998c3

**Description**

The issue is that it is not working as supposed.

**Steps to reproduce**

1. Make one step after the other
2. And then it will crash!

**Fix**

I have an awesome idea on how to fix it!
```

The resulting issue will *look something* like this:

***

**Environment**

OS-X 10.11.6, Python 3.6.0, Commit 173c97d4e13a49b226a170c001a55e82b50998c3

**Description**

The issue is that it is not working as supposed.

**Steps to reproduce**

1. Make one step after the other
2. And then it will crash!

**Fix**

I have an awesome idea on how to fix it!

***