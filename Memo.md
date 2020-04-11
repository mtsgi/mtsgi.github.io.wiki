## How to build and release

1. Merge commits into `build` branch from another branch

1. Run `yarn build` and push it at build

1. Push `/docs` as a subtree to master

```
git subtree push --prefix docs/ origin master
```
