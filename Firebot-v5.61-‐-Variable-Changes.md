# Added
- `$arrayFindWithNull` - Searches akin to $arrayFind but returns actual null instead of string `"null"`
- `$null` - Useful in comparisons
- `$true` - Useful in comparisons
- `$false` - Useful in comparisons

# Breaking Changes

### The following variables now return ("raw") instances instead of JSON strings unless otherwise noted
- All `$array*` variables that previously returned JSON strings
- `$argArray`
- `$bitsCheeredLeaderboard`
- `$customRoleUsers`
- `$objectWalkPath`
- `$quoteAsObject`
- `$readApi`
- `$regexMatches`
- `$setObjectProperty`
- `$subUsers`
- `$userMetadata`
- `$usernameArray`
- `$userRoles`

### The following return ("raw") arrays instead of comma seperated lists
- `$chatMessageAnimatedEmoteUrls`
- `$chatMessageEmoteNames`
- `$chatMessageEmoteUrls`

# Deprecated
The following variables are deprecated. They will continue function in the foreseeable future but are hidden from the $vars UI list

- All `$rawArray*` variables - use the `$array*` equivalent 
- `$rawArgArray` - use `$argArray`
- `$rawBitsCheeredLeaderboard` - use `$bitsCheeredLeaderboard`
- `$rawCustomRoleUsers` - use `$customRoleUsers`
- `$rawObjectWalkPath` - use `$objectWalkPath`
- `$rawQuoteAsObject`
- `$rawReadApi` - use `$readApi`
- `$rawRegexMatches` - use `$regexMatches`
- `$rawSetObjectProperty` - use `$setObjectProperty`
- `$rawUserMetadata` - use `$userMetadata`
- `$rawUsernameArray` - use `$usernameArray`
- `$rawUserRoles` - use `$userRoles`