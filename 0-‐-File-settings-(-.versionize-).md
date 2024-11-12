*Write details about properties :*
- Property name
- Description
- Type of property (bool, string, nothing, ...)
- Default value
- (example of what we can do with / how to use it)

# General options
## Silent
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## DryRun
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## ReleaseAs
- Name : `` ( `string` )
- Default value : `null`
- Description :
Descrption here


## SkipDirty
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## SkipCommit
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## SkipTag
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## SkipChangelog
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## TagOnly
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## IgnoreInsignificantCommits
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## ExitInsignificantCommits
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## CommitSuffix
- Name : `` ( `string` )
- Default value : `null`
- Description :
Descrption here


## Prerelease
- Name : `` ( `string` )
- Default value : `null`
- Description :
Descrption here


## AggregatePrereleases
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## FirstParentOnlyCommits
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


## Sign
- Name : `` ( `bool` )
- Default value : `False`
- Description :
Descrption here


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