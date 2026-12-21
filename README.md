# License Deva

[![npm](https://img.shields.io/npm/v/@indra.ai/deva.license)](https://www.npmjs.com/package/@indra.ai/deva.license) [![Tests](https://github.com/indraai/deva.license/actions/workflows/test.yml/badge.svg)](https://github.com/indraai/deva.license/actions/workflows/test.yml) [![Publish](https://github.com/indraai/deva.feecting/actions/workflows/publish.yml/badge.svg)](https://github.com/indraai/deva.feecting/actions/workflows/publish.yml)

License Deva is the Vedic License Agreement Manager for Deva.world. When it starts, it checks the agent VLA your client supplies against the VLA in its own `package.json`. It only comes online if the two match.

## What you need

- Node.js with npm. License Deva's `package.json` sets `"node": ">=22"` and `"npm": ">=9.5.1"`. Deva Core declares `"node": ">=22"` and `"npm": ">=9.5.1"` in its own `package.json`.
- A project with `"type": "module"` in its `package.json`.

## Install

```bash
npm install @indra.ai/deva.license --save
```

## Two licenses

A running Deva carries two separate licenses, and each is checked on its own.

- **The core license** comes through the client data as `client.VLA`. Deva Core checks it against the core package's VLA in its own `init`, before any Deva loads.
- **The agent license** comes through the feature data as `features.license.devas.license`. License Deva compares it with the VLA in its own `package.json`, and only comes online if the two match.

## The data the agent license check needs

License Deva reads the `license` feature from the client you pass to `init()`. The interface's feature data loader puts it there, and Deva Core loads it into the Deva at startup, so the agent VLA must be in the client before `init()` runs.

```json
"features": {
	"license": {
		"concerns": [],
		"global": [],
		"devas": {
			"license": {"uid": "57822198268335481054"}
		}
	}
}
```

- `devas.license` is the agent VLA. The short form above only shows where it goes. It must be the full `VLA` object from this package's `package.json`, for example:

```js
import pkg from '@indra.ai/deva.license/package.json' with {type:'json'};

const devas = {license: pkg.VLA}; // goes in features.license.devas
```

- The check compares the sha256 of the whole object, so every field has to match exactly.

## Load it

```js
import LicenseDeva from '@indra.ai/deva.license';

const data = await LicenseDeva.init(client); // client data provided by your loader
console.log(data.id.uid);
```

When the check passes, License Deva walks start, enter, done and ready, and prompts `🪪 License Deva Ready > VLA:57822198268335481054`.

## When License Deva stops

If the check fails, License Deva prompts the message, stops, and `init()` resolves with that message.

| You see | Why |
| --- | --- |
| `❌ Bad Personal VLA` | `devas` is there but has no `license` entry. |
| `❌ Invalid VLA Check` | The `license` entry doesn't match this package's VLA, or the client has no `license` feature or no `devas`. |

A stopped Deva can start again. Call `init()` again with a client whose license data passes the check.

## Test it

```bash
npm test
```

The tests build a stub client in code from the core VLA in `@indra.ai/deva/package.json` and the VLA in this package's `package.json`, so no client file is needed. `index.test.js` runs 7 tests. They check that License Deva builds as a Deva and waits offline before init, carries no leftover placeholders, walks to ready and prompts the ready message, matches its agent data, trims text in its utils, stops through the full chain, and refuses to start with a bad agent VLA. The refusal test loads a fresh License Deva instance so it starts from a clean state.

## Files

| File | What it holds |
| --- | --- |
| `index.js` | The License Deva. |
| `package.json` | Package info, the package VLA and the agent data under `data`. |
| `feature/methods.js` | License feature methods for the client feature loader. |
| `help/main.feecting` | The main help page and the License block. |
| `help/corpus.feecting` | The help corpus. |
| `index.test.js` | The tests. |

Copyright ©2000-2026 Quinn Michaels; All rights reserved.  
Owner Signature Required For Lawful Use.  
Distributed under VLA:57822198268335481054 LICENSE.md  
Wednesday, December 2, 2026 - 6:03:16 AM PST
