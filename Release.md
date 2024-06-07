1. Pull and sync the local main branch

2. Start the release
```
git flow release start <NAME> <BASE>
```
You can optionally supply a [BASE] commit sha-1 hash to start the release from. The commit must be on the 'develop' branch.

3. Publish the new branch
4. Make fast changes if needed
5. Bump the tag version
```
git tag <TAG_NUMBER>
```

6. Publish the release
```
git flow release publish <NAME>
```

7. Publish the tag
```
git push --tags
```
