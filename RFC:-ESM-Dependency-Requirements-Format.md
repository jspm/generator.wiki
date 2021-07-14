As ESM libraries embrace the usage of "bare" module specifiers the very logical problem arises - how do they specify and communicate the version and/or source requirements to the library users?

For the libraries that are published to npm  the `package.json`'s `"dependecies"` field serves that purpose. But what should be used for the other sources: 
 - github.com (also handled in the `package.json` spec)
 - deno.land/x/ 
 - framer.com/m/
 - CodeSandbox CDN, etc

### Two Types of Specifies
- rigid, can't be deduplicated, should probably just be URLs
- flexible, can be deduplicated
	- how can tooling access the requirements data? In a http header? a "conventional" endpoint derivable from the module URL? something else?
	- how can tooling access information about available versions from the source? We need some protocol or convention for that. 
	- can the specifier be a URL itself so deduplication is an progressive enhancement?


### Proposed Requirements Formats
#### npm packages
npm packages can be referred to by using a slightly modified version of the standard npm query string that adds support for subpaths:
```
"react-dom/server": "react-dom@^17.0.2/server"
```

#### URLs
Individual modules served from arbitrary URLs can include a semver part at a certain position, e.g. at the end like it's implemented by Framer CDN:
```
"#framer/input": "https://framer.com/m/framer/Input.js@0.26.0"
```
Packages can use a slightly different position for version, e.g. how `deno/x/` does it:
```
"#deno/x/oak": "https://deno.land/x/oak@v7.7.0/mod.ts"
```

The source CDNs can communicate the available versions using a different URL that's deriveable from the module URL, e.g.:
```
https://framer.com/m/framer/Input.js@0.26.0/versions
https://deno.land/x/oak/mod.ts/versions
```