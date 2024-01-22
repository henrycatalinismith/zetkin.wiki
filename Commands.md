## app.zetkin.org

### Start development server

```
yarn devserver
```

### Run playwright tests

#### First time

The playwright tests run their own build and dev server. This means that if you have `yarn devserver` running, you have to kill it before you can run them.

```
yarn playwright
```

#### When retrying

If you've recently run `yarn playwright`, and since then all you've changed are test files, you can skip the build step in your next playwright run by using this command.

```
yarn playwright:skipbuild
```

#### Debugging

By default, the playwright tests run very quickly in headless mode. The `--debug` flag slows things down: it gives you a debugger so that you can control how the tests advance from step to step, and runs it in a regular Chrome window so that you can see what's happening.

```
yarn playwright:skipbuild --debug
```