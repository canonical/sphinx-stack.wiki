# Change log

For the full change log, see the commits or pull requests.
This change log lists big and relevant changes that every user of the starter pack should be aware of and that might require an action.

## 2023/07/10

Summary of relevant changes for the last month:

- Moved the content files that were meant to show how to set up Diataxis documentation to a separate repository: https://github.com/canonical/example-product-documentation

  This leaves only the files that cover configuration and styling in the starter pack, which should make it easier to keep documentation sets in sync with the starter pack.
- Added a header to the documentation to integrate the documentation (hosted on readthedocs) with the product website.
  The header can be customised with the product name and logo, and you can add custom links to the "More resources" section.

  See https://github.com/canonical/sphinx-docs-starter-pack#configure-the-header
- Split the configuration file into a common `conf.py` file and a custom `custom_conf.py` file.
  All project-specific configuration should go into the `custom_conf.py` file, while the `conf.py` file should not be touched.
  This should make it easier to keep the configuration in sync with the starter pack.