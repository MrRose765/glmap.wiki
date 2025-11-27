Welcome to the **glmap** wiki !

This wiki contains the details concerning the creation of the Activity Mapping for GitLab. This activity mapping is an adaptation of [ghmap](https://github.com/uhourri/ghmap) which is designed for GitHub.

This mapping aims to transform raw events from the GitLab API into a structured format that represents the activities of a user on GitLab. This mapping works as :
1. **Event-to-Action Mapping**: Maps raw events to a set of actions. This mapping is defined in a json file.
2. **Action-to-Activity Mapping**: Groups consecutive actions from the same repository into activities. This mapping is also defined in a json file. 

## Supported GitLab API
The currently supported GitLab API version is the `17.10.0-pre`. To know the current API version, you can go to https://gitlab.com/api/v4/version.

> **Note**: Changes to GitLab event payloads may require updates to the mapping configuration. Current changes can be found in the changelog below.

## Changelog (summary)
For detailed history see CHANGELOG.md


- v1.0.0 - 2025-03-25 - **17.10.0-pre**
  - Initial release
