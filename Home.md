# Wiki Pages

The Wiki page of a repository is a great place to store your documentation. 

It (as well as the README, Issues, and Pull Requests pages) uses Markdown language to format text. Markdown is not difficult to learn (somewhere between Microsoft Word and LATEX in terms of complexity). [Here is a useful reference sheet to become familiar with the formatting](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).


# Joining the Vlachos Github Group

The Vlachos group has a Github group where we keep our codes (especially if published). We have 20 private repositories that can be used if your code is in development but I also recommend signing up for a [student pro account](https://education.github.com/discount_requests/new).

Contact me (jlym@udel.edu) if you do not have access to the group.

# Installing the Desktop Application

[Git](https://git-scm.com/) was originally developed for the command line but for simplicity, use the [Github Desktop App](https://desktop.github.com/).

# Using Github

## Creating a repository

A repository is a container for your code. [There are several ways to create a repository](https://help.github.com/en/github/getting-started-with-github/create-a-repo) but for this session, we will create it in the Github Desktop Application.

1. Click 'File'
2. Click 'New Repository'

![create_repository](https://user-images.githubusercontent.com/16866381/72396529-f4885f00-370a-11ea-91a7-0730ec540e7d.png)

3. Fill out the fields in the pop-up window.

![create_repository1](https://user-images.githubusercontent.com/16866381/72396576-1eda1c80-370b-11ea-8fdf-3b06b9079531.png)

4. This creates the repository on your local machine. To upload the repository to the website, click on 'Publish repository'.

![create_repository2](https://user-images.githubusercontent.com/16866381/72396766-bdff1400-370b-11ea-8dc7-617c4e1e6ae6.png)

5. Fill in the relevant information.

![create_repository3](https://user-images.githubusercontent.com/16866381/72396902-3239b780-370c-11ea-8b0b-cfbf3f8b0799.png)

And you're done!

## Cloning a repository

Cloning duplicates a repository to your desktop. This is useful if you want to download code but do not plan on making any changes to Github.

1. Click on 'File'
2. Click on 'Clone Repository'

![clone1](https://user-images.githubusercontent.com/16866381/72397080-b55b0d80-370c-11ea-86f0-9a580e56eeef.png)

3. There are several options but the most flexible way is to use URL. Navigate to the repository on Github. For example, here is the [repository page for pMuTT](https://github.com/VlachosGroup/pMuTT).

![clone3](https://user-images.githubusercontent.com/16866381/72397337-96a94680-370d-11ea-91dd-3511819ee363.png)

4. Click on 'Clone or download'
5. Copy the URL and paste it in the Github Desktop window.

![clone2](https://user-images.githubusercontent.com/16866381/72397216-3e724480-370d-11ea-801f-e8fabf9a4c3b.png)

6. Click 'Clone'

And you're done!

## Forking a repository

Forking duplicates the code to your Github account. This is preferable over cloning when you plan on uploading your changes to Github.

Let's fork this repository.

1. Navigate to the [repository's online page](https://github.com/jonlym/GithubIntro).
2. Click on 'Fork'
![fork1](https://user-images.githubusercontent.com/16866381/72400634-eab92880-3717-11ea-9410-f2ac6ca5e75f.png)
3. Click the desired account (your personal repository)
4. Clone the forked repository to your machine.

## Creating an Issue

Issues are a great way to alert developers of problems, have discussions and keep track of the solutions. Every repository has an issues page.

1. Navigate to the [repository's online page](https://github.com/jonlym/GithubIntro).
2. Click on the 'Issues' tab.

![issue1](https://user-images.githubusercontent.com/16866381/72401089-15f04780-3719-11ea-9af3-6a1e31ada4d3.png)

3. Click on 'New Issue'

![issue2](https://user-images.githubusercontent.com/16866381/72401299-9dd65180-3719-11ea-9b91-9012291eed0e.png)

4. Use a descriptive title and describe the problem. Some useful things to include are:

- the desired outcome
- error messages received (or unexpected outcome)
- pointing out the erroneous lines of code, if possible. 

5. Let us look at [``animals.py``](https://github.com/jonlym/GithubIntro/blob/master/animals.py) and find errors in its code.

```python
class Dog:
    def init(self, name, favorite_color='gray'):
        self.name == name
        self.favorite_color = favorite_color
        
    def bark(self):
        print(('My name is {} and my favorite color is {}. Er... I mean... '
               'bark bark'.format(name, favorite_color)))
```

6. Click 'Submit new issue'

## Committing code

You save your changes by committing. You should commit often but in general only when the code successfully runs.

1. After making the desired changes, write a short but descriptive commit message.

![commit1](https://user-images.githubusercontent.com/16866381/72402262-af6d2880-371c-11ea-9300-8decc5120a75.png)

## Pushing code

Committing only saves your progress on the local machine. Pushing uploads your changes to Github.

1. Click on 'Push origin'

![push1](https://user-images.githubusercontent.com/16866381/72402750-222ad380-371e-11ea-8264-dc68b848d936.png)

## Creating a pull request

1. Navigate to the [repository's online page](https://github.com/jonlym/GithubIntro).
2. Click 'Pull Requests'
![pull_request1](https://user-images.githubusercontent.com/16866381/72402982-bb59ea00-371e-11ea-9527-2d71f841c68c.png)

3. Change the branches to the appropriate options (``Master`` <-- ``Your forked repository``)
![pull_request2](https://user-images.githubusercontent.com/16866381/72402984-beed7100-371e-11ea-934a-f19ed5bb4e68.png)

4. Click 'Create pull request'
![pull_request3](https://user-images.githubusercontent.com/16866381/72402988-c14fcb00-371e-11ea-9317-cb18064f8b2e.png)
