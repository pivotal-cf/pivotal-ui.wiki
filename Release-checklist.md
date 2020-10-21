Copy this checklist to a new tracker story:

Major Release:

- [ ] Verify that the styleguide looks okay in IE11/Edge
- [ ] Verify that the new PUI looks good in Apps Manager (point Apps Manager to local PUI in `package.json`)
  - ```diff
    + "pivotal-ui": "file:../pivotal-ui/dist",
    - "pivotal-ui": "^19.2.3", 
    ```
  - Don't forget to run gulp build to pack the webs into the dist folder
- [ ] Update the styleguide with an upgrade guide
- [ ] Make sure the version number is what you expect it to be in `package.json` (Should be the version you're going to release)
- [ ] Add a link to the previous version of the styleguide on the `/versions` page.
- [ ] Cut a branch (e.g. v9) for PUI and PUI styleguide
- [ ] Create a new pipeline for the new (.e.g. v9) branch
- [ ] Run the CI job to tag the new version in GitHub
- [ ] Git pull to get the new tag then update the changelog with the changes for the new release by running the `update-changelog.sh` script
- [ ] Publish to npm from the command line (`pivotal-ui-ci/publish.sh`). You will need to get the NPM OTP from Sarah's phone.
- [ ] Publish the styleguide to styleguide.pivotal.io
- [ ] Send a release email to rd-all and rd-design (email the pui mailing list once we make it)

Patch/Minor Release:

- [ ] Verify that the new PUI looks good in Apps Manager (point Apps Manager to local PUI in `package.json`)
- [ ] Make sure the version number is what you expect it to be in `package.json` (Should be the version you're going to release)
- [ ] Run the CI job to tag the new version in GitHub
- [ ] Git pull to get the new tag then update the changelog with the changes for the new release by running the `update-changelog.sh` script
- [ ] Publish to npm from the command line (`pivotal-ui-ci/publish.sh`). You will need to work with the current anchor so they can do the multi-factor authentication.

Sample release email:

----

Hi everyone,

**Pivotal UI v18.0.0 has been released!**

This release contains a new color palette, improved button focus states, and more accessible alerts. We have also redesigned our styleguide.

Please check out the [upgrade guide](https://styleguide.pivotal.io/about/upgrade-guide/) for more information on what's new, and feel free to reach out if you have any questions!

**Resources:**
- Documentation and upgrade guide: [styleguide](https://styleguide.pivotal.io/) 
- Pivotal Slack channel: [#pivotal-ui](https://pivotal.slack.com/messages/C055JEPQQ/)
- NPM package: [pivotal-ui](https://www.npmjs.com/package/pivotal-ui)
- GitHub repo: [pivotal-cf/pivotal-ui](https://github.com/pivotal-cf/pivotal-ui)

Thanks!

- Pivotal UI team