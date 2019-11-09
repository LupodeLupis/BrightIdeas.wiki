# How to update the VM

Make sure your in the bright-ideas directory.

1. Checkout stable branch
```
git checkout develop
```

2. Update the branch
```
git pull
```

3. Build production code
```
npm run build
```

4. Restart server
```
forever restart 0
```