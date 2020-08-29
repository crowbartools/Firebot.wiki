### Environment:
- Electronjs (v9+)
- TypeScript (v3+)
- React (v?) + MobX(v?) + Blueprintjs (v?)
- ESLint (v7+)
- (Test suit to be decided)
- (Code formatter to be discussed)

### Contributions:
- Must accept contribution agreement
- Are only accepted through pull requests
- Must be adequately commented
- Must pass linting
- Must include and pass tests
- Must be passed through code formatter
- Must adhere to directory structuring and filename formatting; see below
- Must not have directory names from our exclusion list; see below

### Architecture:
- Circular imports should be avoided
- Communications between front-end and back-end must be abstracted to conform to a standard model
- Local data access must be abstracted to conform to a standard model
- Front end must request all local data from back end
- Streaming platform(s) must be abstracted to conform to a standard model

### Directory and File Names:
- Must use lower-case kebab-style naming
- Must not be of the following: build, builds, dist, docs, grunt, profile, profiles, resources

### Considerations during development:
- 3rd party extension interface should be able to add functionality to firebot but will not be able to modify native functionality
