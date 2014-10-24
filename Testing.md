### Running

The project uses mocha for unit testing which you can run in the vm with:

```bash
make test-dev
```

### Pull requests

Every pull request should be accompanied by a test case(s) that should be reflected in the implementation and how-to demo notes.

### Writing tests

Tests are located in `test/`. 

### Codeship.io testing

We use the Codeship service to automatically test all commits which are pushed to the GitHub repository. i.e. if you publish a branch to GitHub, then it will be tested by Codeship. If you push any commits to a tracked remote branch on GitHub, they will also be tested. 

A few important things to note:
1. The "build" is not really "broken" unless it's the `master` or `develop` branches
2. Ideally, try not to push commits to GitHub if they won't pass tests. If they fail the tests, then try to fix them quickly.
3. Feature branches should always be passing the codeship build before pull requests are submitted for merging. Broken branches should never be merged to `develop`.

If you wish to skip a test, then as per the codeship instructions:
> You can add --skip-ci or [skip ci] to the commit message of the last commit before you push and that push will be ignored.

If you would like access to the codeship build logs, then you need to let @rarkins know and give him your email address to add.