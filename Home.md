# Welcome

The template redevelopment is to focus on a cleaner core code base and integrating WCAG 2.0 Standards
within the V4 Template. 

This Wiki will house basic information on the techniques used to generate the new code.

## Getting Started

- Recommendation is to connect to this Repository via SSH. [Instructions](https://confluence.atlassian.com/bitbucket/set-up-ssh-for-git-728138079.html).
- If you do not have a local [ColdFusion](https://www.adobe.com/products/coldfusion/download-trial/try.html) environment, you might want to get one for testing purposes. 
  - The development environment is free for local installs

## Workflow Model

View the [Workflow Overview](Workflow) prior to continuing on.

1. Local: Pull the latest code from `origin/master`.
  1. Branch from Master and work on your code.
  2. Push to `origin/BRANCHNAME`
  3. Create a pull request
  4. Code will be reviewed and the PR will be merged.
1. **Remote:** Named `origin`. This repository Branches include:
  1. **Master** - Production level code. Nothing merged here without a pull request and code review
  2. **Other Branches** - Feature/Issue/Hotfix branches. Pushed to `origin` merged via pull request.

## Dependencies

[Dependency installation instructions](Dependencies).

* [Git](https://git-scm.com) - Source Control
 - [Bitbucket](https://bitbucket.org) - Remote repository hosting 
* [Node.JS](https://nodejs.org/en/) - Package ecosystem, required for below
 - [NPM](https://www.npmjs.com) - development package management (Grunt)
 - [Bower](http://bower.io) - front-end package management (jQuery, Bootstrap, etc)
 - [Grunt](http://gruntjs.com) - Task Runner (SASS/JS compiler)


## Contributing

Contributions to this repository should be made using the [GitHub Flow](Workflow) branching model linked above. 

1. Keep the master branch clean, branch all work off of it.
2. Commit and commit often. Use these [guidelines](Commit-Guidelines) for commit messages.
3. Feature branches get pushed to remote.
4. Open a pull request at bitbucket.org once dev has been updated.

## Deployment

**These commands may change and/or update once development starts moving.** This is a reference guide from the previous repository.

Grunt commands will be used to deploy code locally, dev or to production. The following commands are the available, check Gruntfile.js for additional commands:

* `grunt watch` - Watches all files in the SCSS, JS or Image folders. Will compile/concat/minify as appropriate for the file changed. Should always be running when modifying files.
* `grunt dev` - Similar to `watch` but will only run tasks once. This should be used to get a development copy of the SASS files (with comments, nested format)
* `grunt live` - Similiar to `dev` but compiles with production in mind. JS and CSS files are minified.
* `grunt launch-dev` - Runs `grunt dev` and copies the files to `\Volumes\webcontent\webdev\temp-v4`
* `grunt launch-live` - Runs `grunt live` and copies files to `\Volumes\webcontent\xu\live\Templates\temp-v4.1` - Should only ever be run from master

Other tasks can be found in `Gruntfile.js` and can be run as follows: `grunt TASK:SUBTASK`