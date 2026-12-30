cookbook-rb-netflow2kafka CHANGELOG
===============

## 1.0.6

  - Miguel Negrón
    - [36b7810] Merge pull request #12 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [a33d7ec] Add the cookbook dependencies and the installed packages to the SBOM

## 1.0.5

  - Miguel Negrón
    - [6833a32] Merge pull request #11 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [16b4898] Update the pinned actions to their Node 24 versions

## 1.0.4

  - Miguel Negrón
    - [8169f7f] Merge pull request #7 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [c15642a] Pin the CI tools and restrict the workflow token

## 1.0.3

  - Miguel Negrón
    - [2ebebf8] Merge pull request #6 from redBorder/bugfix/rpm_release
  - manegron
    - [2ebebf8] Use the same RPM release as the other cookbooks

## 1.0.2

  - Miguel Negrón
    - [eb43565] Merge pull request #5 from redBorder/feature/sbom
  - manegron
    - [eb43565] Generate the SBOM and the vulnerability report of each release

## 1.0.1

  - Miguel Negrón
    - [011e742] Merge pull request #4 from redBorder/bugfix/optional_data_bag_item_decrypt
    - [3d5d613] Merge pull request #3 from redBorder/improvement/optional_data_bag_items
  - manegron
    - [011e742] Merge pull request #4 from redBorder/bugfix/optional_data_bag_item_decrypt
    - [da4d6e3] Decrypt optional data bag items inside optional_data_bag_item
    - [3d5d613] Merge pull request #3 from redBorder/improvement/optional_data_bag_items
    - [6ae5749] Load optional data bag items without misleading errors

## 1.0.0

  - Miguel Negrón
    - [c38f9ff] Merge pull request #2 from redBorder/improvement/#27292_remove_consul
  - manegron
    - [c38f9ff] Merge pull request #2 from redBorder/improvement/#27292_remove_consul
    - [3e6d15c] Remove consul dependencies

## 1.1.0



## 1.0.6

  - manegron
    - [bbf5389] Upload cookbook only if opscode-erchef is active
    - [fe5416d] Merge branch 'master' into development
    - [16ed7f4] Change log level
    - [ec5e5c2] Bump version
    - [eee3470] Add extra check
    - [0d2902e] Bump version
    - [1310b67] Add rescue
  - Miguel Negrón
    - [fe5416d] Merge branch 'master' into development

## 1.0.5

  - manegron
    - [eee3470] Add extra check
    - [0d2902e] Bump version
    - [1310b67] Add rescue

## 1.0.4

  - manegron
    - [1310b67] Add rescue

## 1.0.3

  - manegron
    - [65a9830] Move service definition to the top

## 1.0.2

  - jnavarrorb
    - [639b0f9] Remove executable permissions on non-executable files

## 1.0.1

  - nilsver
    - [6a91294] remove flush cache

## 1.0.0

  - Miguel Negrón
    - [88dc4e1] Improvement/boost installation stage 1 (#8)

## 0.0.10

  - Miguel Negrón
    - [8cbe7c0] Add pre and postun to clean the cookbook

## 0.0.9

  - Miguel Negrón
    - [ff7dfdb] Merge branch 'development' into improvement/fix_lint
    - [b425caa] Lint recipes 2
    - [38b85ad] Lint providers 2
    - [7b47f64] Lint helper 2
    - [1199695] Lint f2k tempalte renderer
    - [9102faf] Lint providers
    - [a4f901f] Lint libraries
    - [02226fd] Lint helper
    - [a582b57] Lint resources
    - [0f27ed5] Lint attributes
    - [5e43f1c] Update f2k_template_renderer.rb
    - [3458db9] Update f2k_template_renderer.rb
    - [ce7f33d] Update config.rb
    - [9d9692b] Update default.rb
    - [a570e81] Update README.md
    - [d1a8d0d] Update rpm.yml
    - [5e12ef6] Update metadata.rb

This file is used to list changes made in each version of the example cookbook.

0.0.1
-----
- [Alberto Rodríguez <arodriguez@redborder.com]
  - COMMIT_REF Initial release of cookbook example

- - -
Check the [Markdown Syntax Guide](http://daringfireball.net/projects/markdown/syntax) for help with Markdown.

The [Github Flavored Markdown page](http://github.github.com/github-flavored-markdown/) describes the differences between markdown on github and standard markdown.
