#### `package.json`
```json
{
	"scripts": {
		"rm": "rm -rf lib && rm -rf hooks && rm -rf node_modules && rm -rf platforms && sleep 1 && npm run rmjs",
		"rmp": "rm -rf platforms && sleep 1",
		"rmjs": "find app -iname *.js ! -name *.min.js -delete"
	}
}
```

#### `rm`
This script is useful for those `wtf` moments where something isn't working, but you're sure it should be. Most of the time this occurs when installing or modifying plugins. This will completely clean your entire project folder.

- Afterwards, run `npm install && tns install`

#### `rmp`
This script will clean your platforms folder.

- Afterwards, run `tns install`

#### `rmjs`
This script is extremely useful if you develop with `TypeScript` or `Angular2`. This will remove all `.js` files the compiler creates. If for whatever reason you did some renaming/deleting of files and folders, `TypeScript` will not delete the original `.js` files.

- Afterwards, run `tns prepare <platform>` or `tns run <platform>`