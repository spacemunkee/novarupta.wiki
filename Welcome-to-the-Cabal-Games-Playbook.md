## Description

This document describes how we work. It contains tools we use, coding standards, style guides, and best practices. As the work evolves, so to will this document.

## Method

The method we use is based on this **[excellent](https://gamedevelopment.tutsplus.com/articles/1gam-how-to-succeed-at-making-one-game-a-month--gamedev-3695)** article by [@McFunkypants](https://twitter.com/McFunkypants). **Please read the article in its entirety.**

## Style Guide

### Coding Standards

We've decided to use the standards set forth by the community and the YYG team (slightly modified).

**Naming Conventions**

Naming will use single letter prefixes followed by an underscore. There are two exceptions. Tilesets use two letters and scripts don't have a prefix. They are simply named for the function. 

|Prefix |Type |
|----------|------------|
|o_ |Objects |
|s_ |Sprites |
|a_ |Audio|
|f_ |Fonts|
|ts_ |Tileset|
|r_ |Room |

**Other Items Of Note**

Variable names and functions follow snake case.
```
variable_name
```
Opening brackets are placed on the same line as the statement.
```
if(this == that) {
  // do something
}
```
## Tools

### GameMaker Studio 2

GameMaker Studio 2 is the engine used for primary development of the game. It can be found at [YOYO Games website](http://www.yoyogames.com).

### Trello

Trello is used to manage the work that needs to be completed. Any task that needs to be done or feature that needs to be created must be kept in Trello and moved appropriately through the swim lanes. The swim lanes are defined as follows:

* **Backlog** - Contains _all_ tasks and features for the game, even those on the wishlist.
* **Todo** - Contains tasks that have been agreed upon for the current iteration. The team will discuss what is wanted in the next iteration. The features that make up that iteration are then moved from the Backlog to the Todo lane.
* **Doing** - This is what is currently being worked on. When moved from the Todo lane to the Doing lane, the team member must assign themselves if they are not already assigned so that responsible parties can be tracked.
* **Done** - Once tested and the feature is merged into the base code on the github repository, the card can be moved into the Done lane.

The Trello board can be found [here](https://trello.com/b/f0wrpnAz/novarupta).

### Github

Github is used to host the git repository for version control. Below is the workflow for git.

The first thing you must do is clone the repo.

```
git clone https://github.com/spacemunkee/novarupta.git
```

Once that is completed, updates should follow these steps:

1. Make sure you have the latest.
```
git pull origin master
```
2. Create a feature branch.
```
git checkout -b make-character-move
```
3. Make changes and commit. Remember to put a meaningful commit message. See this [example](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message). Especially #3. Also, remember to commit to your local branch often.
4. After committing your final feature commit, you'll want to make sure you have the latest from the repo again. Switch back to master, pull down latest, then switch back to your feature branch and merge it in. You'll then want to switch back to master and merge it the other way. This may seem redundant, but trust me, you want to do it in this order. If you hose up a merge, you want it to be on a feature branch and not on master. Another option is to branch off of the feature branch into a merge branch. That is up to the developer.
```
git checkout master
git pull origin master
(assuming there were changes...)
git checkout make-character-move
git merge master
(assuming merge went well...)
git checkout master
git merge make-character-move
```
5. You're now free to push your changes into the repo.
```
git push origin master
```
6. If everything is merged correctly, you can now delete the old feature branch before starting the new.
```
git branch -d make-character-move
```

**Note: ** There are advanced techniques not currently used such as forking and using a Pull Request model, rebasing, etc... We won't move to these models unless we run into problems.