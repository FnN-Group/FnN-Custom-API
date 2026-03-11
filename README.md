# FnN Custom API

Short description
-----------------
FnN Custom API provides lightweight JSON/sample files and small scripts that people can view or download directly from the web UI or via raw file URLs. These are useful for Axios-style JS data pulling, shop rotators, demo frontends, or quick integrations.

Note: This README does not include example file links — add your own files under `examples/` or `scripts/` and they will be easy for people to fetch.

Quick links — browse or fetch files
-----------------------------------
- Repository (browse files in the web UI): https://github.com/FnN-Group/FnN-Custom-API
- Raw file pattern (replace <path-to-file> with the path in this repo):
  ```
  https://raw.githubusercontent.com/FnN-Group/FnN-Custom-API/main/<path-to-file>
  ```
- To fetch a file in the browser: open the file in GitHub, click "Raw" and copy the URL.
- To download via curl:
  ```bash
  curl -o myfile.json https://raw.githubusercontent.com/FnN-Group/FnN-Custom-API/main/examples/your-file.json
  ```

Using the repo files directly with Axios (examples)
--------------------------------------------------
Install Axios:
```bash
npm install axios
```

1) Basic GET from a raw URL (replace RAW_URL with your file URL)
```js
const axios = require('axios');

async function fetchJson(rawUrl) {
  try {
    const res = await axios.get(rawUrl);
    return res.data;
  } catch (err) {
    console.error('fetch error', err.message);
    throw err;
  }
}

// Example usage:
// const RAW_URL = 'https://raw.githubusercontent.com/FnN-Group/FnN-Custom-API/main/examples/your-file.json';
// fetchJson(RAW_URL).then(data => console.log(data));
```

2) Example shop rotator pattern (use your JSON shape)
```js
const axios = require('axios');

async function pickRandomWeighted(rawUrl) {
  const { data } = await axios.get(rawUrl);
  // Expect data = [{ id, weight, url }, ...]
  const weighted = data.flatMap(item => Array(item.weight || 1).fill(item));
  return weighted[Math.floor(Math.random() * weighted.length)];
}

// Example usage:
// const RAW_URL = 'https://raw.githubusercontent.com/FnN-Group/FnN-Custom-API/main/examples/shoprotator.json';
// pickRandomWeighted(RAW_URL).then(pick => console.log('Selected:', pick));
```

3) Fetch then POST to an API (forwarding pattern)
```js
const axios = require('axios');

async function fetchAndPost(srcRawUrl, targetApi, token) {
  const { data } = await axios.get(srcRawUrl);
  const res = await axios.post(targetApi, data, {
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { Authorization: `Bearer ${token}` } : {})
    }
  });
  return res.data;
}
```

Our file structure
------------------------------------------
Very simple: https://github.com/FnN-Group/FnN-Custom-API **/what-ever.json** 
Current files are: `Asteria-API.json`, `Athena-API.json`

Quickstart (replace with your real commands)
--------------------------------------------
1. Browse or download files from the repo web UI — no clone required if you only need example JSON/scripts.
2. Install dependencies:
   ```
   npm install
   ```
3. Run the app (if applicable):
   ```
   npm start
   ```

Testing
-------
- Run unit and integration tests (replace with the repo's actual test command):
  ```
  npm test
  ```

Maintainers / Contact
---------------------
- Repo contact: FnN Group (use Issues for support or discussion).
- For quick questions, open an Issue and tag a maintainer or use Discussions if enabled.

Notes / TODO
-----------
- Add your example files under `examples/` and scripts under `scripts/` when ready — they will be easy for others to fetch via raw URLs.
- Fill in project-specific commands and runtime details.
