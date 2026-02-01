For usage of GitHub Copilot there are good guides by GitHub itself eg https://docs.github.com/en/copilot/get-started/quickstart. Basically, you need to have the right license with GitHub and then can start in GitHub GUI, in the IDE of your choice (with github Copilot integration), or with copilot cli, right away. For c:geo you usually need to work in your own c:geo fork though.

There's no c:geo-specific guide for Copilot (to my knowledge). But I guess c:geo's handling of Copilot can be summarized like this:
c:geo is prepared for Copilot usage, but each contributor remains responsible for everything created in his/her name (with or without Copilot or other tools).

"Prepared for Copilot" means:

   - The c:geo repository contains instructions for Copilot on what the project is, how to execute compiles and test runs and how the project is structured to help Copilot creating high quality outputs. This refers to this file: https://github.com/cgeo/cgeo/blob/master/.github/copilot-instructions.md. This file is automatically used by Copilot agents when running on c:geo repositories (or forks from it) - nothing to be done by the developer.
   - The c:geo's github action CI contains setup instructions for a build environment in which a GitHub agent may run in order to produce high-quality results (especially it enables GitHub Copilot to compile, test and check c:geo code while running). This refers to this file: https://github.com/cgeo/cgeo/blob/master/.github/workflows/copilot-setup-steps.yml.
   - The c:geo's main repository Copilot firewall rules are adjusted to the specfic needs of c:geo code compilation/testing/checking. However, those rules are repository-specific and might need to be adjusted when using Copilot in your own enviroment (eg fork of c:geo).

There's a limitation of Copilot agent unfortunately: GitHub Copilot Agent cannot work or create with Pull Requests from one repository to another. This means our normal developer workflow cannot be applied here fully. Thus non-core-developers (with no write access to main repository) unfortunately have to do Copilot work on their own fork and create an explicit PR themselves from their fork to the main repository once they feel the code is ready.

“Each contributor remains responsible for everything created under their name” means:

   - c:geo was, is and will always be a project that welcomes all developers to contribe.
   - How a developer creates a contribution (coding him/herself, using AIs of all sorts or whatever) is entirely up to the developer.
   - However, the end result stays in the responsibility of said developer on a code level, and he/she needs to be able to understand it.
   - For example, if a PR is created by a developer using Copilot and in review a question towards the code arises, then an answer like "I don't know, this was created by Copilot" is not acceptable.

