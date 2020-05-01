The official Pivotal UI documentation is the [Pivotal UI Styleguide](https://styleguide.pivotal.io/). The code for the styleguide lives in the [pivotal-cf/pui-styleguide](https://github.com/pivotal-cf/pui-styleguide) repo.

All text content and code examples are written in Markdown files that live in the [`docs` directory](https://github.com/pivotal-cf/pui-styleguide/tree/master/docs). To improve/add documentation, you probably only need to edit files in the `docs` directory.

The preferred ways of contributing documentation changes are as follows:

# Making changes directly on GitHub

This is the easiest/fastest way to make changes, but when doing this you will not be able to preview your changes in the styleguide as you're making them (you'll have to rely on GitHub's Markdown preview).

1. Find the page that you would like to edit in the `docs` directory.

2. Click the "Edit this file" button (a pencil icon) and make the changes you'd like to make.

3. When finished, choose the option to commit the changes to a new branch and start a pull request.

4. Soon, someone from the Pivotal UI team will review the pull request and either accept the changes or discuss next steps.

Once the pull request is accepted, the change will go through our pipeline. Next time we deploy the styleguide to production, your change will be visible at [styleguide.pivotal.io](https://styleguide.pivotal.io/).

# Making changes on your computer

If you'd prefer to preview your changes as you're making them, follow these steps.

1. Clone the styleguide repo to your computer and install dependencies:

```bash
git clone https://github.com/pivotal-cf/pui-styleguide.git && cd pui-styleguide && yarn
```

2. Create a new branch for your changes:

```bash
git checkout -b fix-typo-in-buttons-docs
```

3. Start up the styleguide locally:

```bash
yarn start
```

4. Make the changes you'd like to make in your code editor and commit them.

5. Push them to your new branch in our repo:

```bash
git push -u origin fix-typo-in-buttons-docs
```

6. Open a pull request on GitHub to merge your branch into `master`.

7. Soon, someone from the Pivotal UI team will review the pull request and either accept the changes or discuss next steps.

Once the pull request is accepted, the change will go through our pipeline. Next time we deploy the styleguide to production, your change will be visible at [styleguide.pivotal.io](https://styleguide.pivotal.io/).

## Running Units
We use "jest" to run the unit tests. You can either run `jest` or `yarn run test`
  - Be aware that the font validator test only works if python2 is your "python" executable.