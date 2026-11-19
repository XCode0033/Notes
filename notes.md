

## Main ones
` git switch -c something/something `
` git push -u origin something/something `
` git branch -d something/something `

` git switch main `
` git branch a `

` git add path/to/changed-file `


# Before a deploy 
` git switch main && git pull `
` git branch -d react/short-name ` to delete branch afterwards.
## To enter the branch
### create and move to it in one command.
` git switch -c something/something `


### Move to another branch
` git switch main `

### View branches, show all local branches with an ` * ` next to the active one.

`git branch a `

### View branche commit graph: Display a clean visua; tree of branches and recent commits

`git log --all --decorate --oneline --graph`

### Find branches containing a commit: Check which already include a specific commit hash

` git branch --contains <commit-hash> `


### Push a new local branch to remote:Publish and set up tracking

` git push -u origin something/something `


### Delete a merged local branch: Safely remove a local branch after its changes have been merged.

` git branch -d something/something `




to clear native cahce
` cd native && npx expo start -c `

To access mac view from phone, BE ON PHONE HOTSPOT FOR IT TO WORK:
` npm run dev:remote -- --host `