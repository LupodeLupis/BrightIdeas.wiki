# Project Architecture

# Working on the Project
Clone the repo to your local machine
```
git clone https://github.com/LupodeLupis/BrightIdeas.git
```

Change directories

```
cd bright-ideas
```

Install Angular CLI 
```
npm install -g @angular/cli
```

Install dependencies
```
npm install
```

Make a copy of mysql config file
```
cp mysql-config.js mysql-config-cp.js
```

Enter DB credentials in mysql-config-cp.js

# Developer Guide
[Must Read for developers](https://github.com/LupodeLupis/BrightIdeas/wiki/Git-Hub)

## Creating Features
Make sure to branch off of develop
```
git checkout develop
```

Pull latest code from the develop branch into your local develop branch
```
git pull develop
```

Name your features like below. Replace only "yourfeature" with whatever you want to call it.
```
git checkout -b feature-yourfeature
```

Push the branch from your local to the repo so everyone can see it
```
git push origin feature-yourfeature
```

# Group 5 Website
* [Group Website](http://zenit.senecac.on.ca/~prj666_193a05/overview.html)
* [Professor Website](https://zenit.senecac.on.ca/~emile.ohan/prj666/index.html)





