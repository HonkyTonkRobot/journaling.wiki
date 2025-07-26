# This is my Project start wiki.
I keep here with my journals because well you need a repo for the wiki repo to exist. And just like my journal this a living thing that shows my learning progress, and people can give me feedback on it since it's public.

How the repo works when you open up one of your git repo's on GitHub. Navigate to the wiki page, and at the bottom right you'll see a link to clone down your wiki repo. This is a completely separate repo to your codebase and has no effect on your codebase.

make your edits push it back up, or make a copy for your next repo.

All you need to do is:

```zsh
git clone https://github.com/user-name/NEW_REPO.wiki
```

then copy the repo from your template repo to your new repo

```zsh
cp CURRENT_REPO.wiki/* NEW_REPO.wiki/
```

Current repo is the name of your repo
this repo is `journaling` so the wiki would be `journaling.wiki`

Then you need to connect to your remote like any other repo.

