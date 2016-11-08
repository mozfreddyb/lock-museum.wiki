Welcome to the lock-museum wiki!

# Contributing
Please file pull requests, I'll happily incorporate new things!

## Adding new tests (i.e., new websites to screenshot)
1. Start a screenshot test for the with the usual list of browsers on crossbrowsertesting.com and note down the test id.
2. add the ID to the `screenshotTests` object in `getLatest.js` and `requestNewScreenshot.js`: This requires you to think of a meaningful name (this is not user facing)
3. invent a short name that corresponds to the name above and add it to the test filter form in `index.html` (input, and label elements)
4. Compare with [https://github.com/mozfreddyb/lock-museum/commit/10a770c4e5bfd6b4f5535498b436da6dca7dc918]
5. Done! Commit and file a pull request.