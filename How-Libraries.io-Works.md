Everything in Libraries.io begins with [package managers](https://github.com/librariesio/libraries.io/wiki/Package-Managers), on a regular basis background tasks find new or updated libraries from each of those packages managers, libraries cannot be added to the system unless they exist on one of those package managers.

Each library is stored in the [Project](https://github.com/librariesio/libraries.io/blob/master/app/models/project.rb) table, if that libraries package manager supports published version numbers each new version is stored in the [Version](https://github.com/librariesio/libraries.io/blob/master/app/models/version.rb) table and if the package manager supports library dependencies then they are recorded in the [Dependency](https://github.com/librariesio/libraries.io/blob/master/app/models/dependency.rb) table.

Libraries.io will then augment package manager data with data from GitHub if one is referenced in the package manager. GitHub repositories will be downloaded and stored in the [GitHubRepository](https://github.com/librariesio/libraries.io/blob/master/app/models/github_repository.rb) table, on creation a background Sidekiq task is kickd off to download related information from GitHub including:

- [Readme](https://github.com/librariesio/libraries.io/blob/master/app/models/readme.rb)
- [Git tags](https://github.com/librariesio/libraries.io/blob/master/app/models/github_tag.rb)
- [Contributors](https://github.com/librariesio/libraries.io/blob/master/app/models/github_contribution.rb)
- Owner ([GitHub user](https://github.com/librariesio/libraries.io/blob/master/app/models/github_user.rb) or [GitHub Org](https://github.com/librariesio/libraries.io/blob/master/app/models/github_organisation.rb))
- Source repository if it's a fork
- [Dependency Manifests](https://github.com/librariesio/libraries.io/blob/master/app/models/manifest.rb)

# TODO

- SPDX license normalization
- Repository Dependencies
- Falling back to GitHub tags when no versions available
- Notifications
- Webhooks
- Repository monitoring
- GitHub Firehose
- Deprecated and unmaintained detection
- Removal detection
- Recommendations
- SourceRank
- Distributed package managers (Carthage)
- Firehose
- Rest API
- Dependency warnings
- Project suggestions
- Project mutes
- Subscriptions