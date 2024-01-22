## Start development server

```
yarn devserver
```

## Run playwright tests

### First time

The playwright tests run their own build and dev server. This means that if you have `yarn devserver` running, you have to kill it before you can run them.

```
yarn playwright
```

### When retrying

If you've recently run `yarn playwright`, and since then all you've changed are test files, you can skip the build step in your next playwright run by using this command.

```
yarn playwright:skipbuild
```

### Debugging

```
yarn playwright:skipbuild --debug
```