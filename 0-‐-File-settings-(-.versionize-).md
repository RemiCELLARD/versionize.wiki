*Write details about properties :*
- Property name
- Description
- Type of property (bool, string, nothing, ...)
- Default value
- (example of what we can do with / how to use it)

# General options
## Silent
## DryRun
## ReleaseAs
## SkipDirty
## SkipCommit
## SkipTag
## SkipChangelog
## TagOnly
## IgnoreInsignificantCommits
## ExitInsignificantCommits
## FirstParentOnlyCommits
## CommitSuffix
## Prerelease
## AggregatePrereleases

# CommitParserOptions
*(What is the purpose of this parameter ?? I don't know what it does for me.)*
- HeaderPatterns (list of string)

# Project options
*Describe how it's work and when we have to use it*
- Name
- Path
- TagTemplate
- Changelog

# Changelog options
- Header
- Path
- IncludeAllCommits
- Sections
- LinkTemplates

## Changelog section
- Type
- Section
- Hidden

## Changelog template (add reference to your workitems, issues, PR, ...)
*Describe how it's work and when we have to use it*
- IssueLink
- CommitLink
- VersionTagLink

*Words that will be replaced by the program* :
- `{issue}` => issue Id
- `{commitSha}` => commit Sha
- `{version}` => version