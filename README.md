# Benefit app – testing environment

This repository hosts the **testing version** of the Benefit app's user interface:
https://fisma-benefit-app-testing.github.io/scalingo/

The testing version is used to check new changes before they go to production. Its data is test data only.

## Please note

- **Don't change repo name.** It's the testing site's address.
- **Don't edit files here.** Make any code changes in benefit-app instead.
- **Not updated or not working?** Check the latest run of the **Deploy Scalingo testing** workflow under the **Actions** tab in benefit-app.

## Why a separate org and repo for testing?
GitHub gives each organization only one `github.io` address. This organization was created for testing so that the testing and production frontends have different addresses. The production frontend is published from the [fisma-benefit-app/benefit-app](https://github.com/fisma-benefit-app/benefit-app) repository, while the testing frontend is published from this repository. This keeps the two environments isolated: deployments to one don't affect the other, and logins and browser data aren't shared between them. The code for both still lives in benefit-app.

## How it gets updated

**Updates happen automatically. Nobody needs to do anything in this repository.**

1. A developer's change is merged into the `main` branch of the [benefit-app](https://github.com/fisma-benefit-app/benefit-app) repository.
2. An automated job in benefit-app (the **Deploy Scalingo testing** workflow in GitHub Actions) builds the user interface for the testing environment.
3. The job copies the finished files into the `scalingo` folder on this repository's `gh-pages` branch.
4. GitHub Pages publishes the new version at the address above, usually within a few minutes.

At the same time, the testing server (the backend) on Scalingo updates itself from the same `main` branch. The two update separately, so for a short while after a change the user interface and the server may be on different versions.

To see which version of the user interface is live, open https://fisma-benefit-app-testing.github.io/scalingo/version.json. Its `sha` is the benefit-app commit it was built from. Compare it to the latest commit on `main` in benefit-app, or to the latest deployment of `benefit-testing` in Scalingo to check that the server is on the same version.

## Setup

These settings make the automatic updates work. If one of them is removed or changed, updates stop.
**Do not change these settings unless you're sure you want to do that!**

**In this repository**
- **Settings → Pages:** the site is published from the `gh-pages` branch, root folder.
- **Settings → Deploy keys:** a deploy key with **write access**. It lets the job in benefit-app add files to this repository, and only to this repository.
- **Repository name:** keep it as `fisma-benefit-app-testing.github.io`. That name gives the site its address. Renaming the repository changes the address.

**In the testing organization**
- Deploy keys must be allowed in the organization settings. Otherwise the key above can't be used.

**In benefit-app** (Settings → Secrets and variables → Actions)
- Secret `TESTING_PAGES_DEPLOY_KEY`: the private half of the deploy key above.
- Variable `SCALINGO_TESTING_URL`: the address of the testing server, `https://benefit-testing.osc-fr1.scalingo.io`.

**On Scalingo** (app `benefit-testing`)
- `CORS_ALLOWED_ORIGINS` includes `https://fisma-benefit-app-testing.github.io`. Without it, the browser blocks the user interface from talking to the server, and logging in fails.
