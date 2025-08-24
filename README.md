# Creates the starter project files and zips them into desktop-workflow-starter.zip
$root = Join-Path $PWD "desktop-workflow-starter"
Remove-Item -Recurse -Force $root -ErrorAction SilentlyContinue

# create directories
New-Item -ItemType Directory -Path $root
New-Item -ItemType Directory -Path (Join-Path $root "server")
New-Item -ItemType Directory -Path (Join-Path $root "renderer")
New-Item -ItemType Directory -Path (Join-Path $root "data") | Out-Null

# package.json
@'
{
  "name": "desktop-workflow-starter",
  "version": "0.1.0",
  "description": "Minimal Electron + Express local workflow runner (Windows-focused)",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "dev": "electron .",
    "build": "electron-builder --win nsis"
  },
  "author": "you",
  "license": "MIT",
  "dependencies": {
    "better-sqlite3": "^8.2.0",
    "express": "^4.18.2",
    "keytar": "^7.10.0",
    "node-fetch": "^2.6.7",
    "electron": "^26.2.0"
  },
  "devDependencies": {
    "electron-builder": "^24.6.0"
  },
  "build": {
    "appId": "com.yourcompany.desktopworkflow",
    "files": [
      "**/*"
    ],
    "win": {
      "target": [
        "nsis"
      ]
    },
    "nsis": {
      "oneClick": false,
      "perMachine": false
    }
  }
}
'@ | Out-File -FilePath (Join-Path $root "package.json") -Encoding UTF8

# main.js
@'
const { app, BrowserWindow } = require("electron");
const path = require("path");

async function createWindow() {
  // Start the embedded server; it returns the listening port.
  const server = require("./server/server");
  const port = await server.start();

  const win = new BrowserWindow({
    width: 1100,
    height: 800,
    webPreferences: {
      contextIsolation: true,
      nodeIntegration: false
    }
  });

  const url = `http://localhost:${port}/`;
  win.loadURL(url);
}

app.whenReady().then(createWindow);

app.on("window-all-closed", () => {
  if (process.platform !== "darwin") {
    app.quit();
  }
});
'@ | Out-File -FilePath (Join-Path $root "main.js") -Encoding UTF8

# server/server.js
@'
const express = require("express");
const path = require("path");
const http = require("http");
const bodyParser = require("body-parser");
const db = require("./db");
const runEngine = require("./runner");
const keytar = require("keytar");

const server = express();
server.use(bodyParser.json());

// Serve static UI from /renderer
server.use(express.static(path.join(__dirname, "../renderer")));

// API: list workflows
server.get("/api/workflows", (req, res) => {
  try {
    const all = db.getAllWorkflows();
    res.json({ ok: true, workflows: all });
  } catch (err) {
    res.status(500).json({ ok: false, error: err.message });
  }
});

// API: save workflow
server.post("/api/workflows", (req, res) => {
  try {
    const { id, name, nodes } = req.body;
    const saved = db.saveWorkflow({ id, name, nodes });
    res.json({ ok: true, workflow: saved });
  } catch (err) {
    res.status(500).json({ ok: false, error: err.message });
  }
});

// API: run workflow
server.post("/api/run/:id", async (req, res) => {
  try {
    const id = req.params.id;
    const wf = db.getWorkflow(id);
    if (!wf) return res.status(404).json({ ok: false, error: "Not found" });
    const result = await runEngine.runWorkflow(wf);
    res.json({ ok: true, result });
  } catch (err) {
    res.status(500).json({ ok: false, error: err.message });
  }
});

// API: credential storage (simple demo)
server.post("/api/credentials", async (req, res) => {
  try {
    const { account, secret } = req.body;
    await keytar.setPassword("desktop-workflow-starter", account, secret);
    res.json({ ok: true });
  } catch (err) {
    res.status(500).json({ ok: false, error: err.message });
  }
});

server.get("/api/credentials/:account", async (req, res) => {
  try {
    const account = req.params.account;
    const secret = await keytar.getPassword("desktop-workflow-starter", account);
    res.json({ ok: true, secret });
  } catch (err) {
    res.status(500).json({ ok: false, error: err.message });
  }
});

let httpServer = null;

module.exports = {
  start: () => {
    return new Promise((resolve, reject) => {
      db.init(); // ensure DB initialized
      httpServer = http.createServer(server);
      // use port 0 to pick a free port
      httpServer.listen(0, "127.0.0.1", () => {
        const addr = httpServer.address();
        const port = addr.port;
        console.log("Server listening on", port);
        resolve(port);
      });
      httpServer.on("error", reject);
    });
  },
  stop: () => {
    if (httpServer) httpServer.close();
  }
};
'@ | Out-File -FilePath (Join-Path $root "server\server.js") -Encoding UTF8

# server/db.js
@'
const path = require("path");
const fs = require("fs");
const Database = require("better-sqlite3");

const DB_PATH = path.join(__dirname, "../data/workflows.db");

let db;

function init() {
  const dir = path.dirname(DB_PATH);
  if (!fs.existsSync(dir)) fs.mkdirSync(dir, { recursive: true });
  db = new Database(DB_PATH);
  db.prepare(`CREATE TABLE IF NOT EXISTS workflows (
    id TEXT PRIMARY KEY,
    name TEXT,
    nodes TEXT,
    created_at INTEGER
  )`).run();
}

function saveWorkflow({ id, name, nodes }) {
  const now = Date.now();
  const nodesJson = JSON.stringify(nodes || []);
  const existing = getWorkflow(id);
  if (existing) {
    db.prepare("UPDATE workflows SET name = ?, nodes = ? WHERE id = ?").run(name, nodesJson, id);
  } else {
    const newId = id || String(now);
    db.prepare("INSERT INTO workflows(id, name, nodes, created_at) VALUES(?,?,?,?)").run(
      newId,
      name || "Untitled",
      nodesJson,
      now
    );
  }
  return getWorkflow(id || String(now));
}

function getWorkflow(id) {
  if (!id) return null;
  const row = db.prepare("SELECT * FROM workflows WHERE id = ?").get(id);
  if (!row) return null;
  return {
    id: row.id,
    name: row.name,
    nodes: JSON.parse(row.nodes),
    created_at: row.created_at
  };
}

function getAllWorkflows() {
  const rows = db.prepare("SELECT * FROM workflows ORDER BY created_at DESC").all();
  return rows.map(r => ({
    id: r.id,
    name: r.name,
    nodes: JSON.parse(r.nodes),
    created_at: r.created_at
  }));
}

module.exports = { init, saveWorkflow, getWorkflow, getAllWorkflows };
'@ | Out-File -FilePath (Join-Path $root "server\db.js") -Encoding UTF8

# server/runner.js
@'
const fetch = require("node-fetch");

// Very small sequential runner that supports nodes of type "httpRequest".
// Workflow format:
// { id, name, nodes: [ { type: "httpRequest", method: "GET", url: "https://...", headers: {...}, body: "..." } ] }

async function runWorkflow(workflow) {
  const logs = [];
  const nodes = workflow.nodes || [];
  for (let i = 0; i < nodes.length; i++) {
    const n = nodes[i];
    logs.push({ idx: i, node: n, status: "running" });
    try {
      if (n.type === "httpRequest") {
        const resp = await fetch(n.url, {
          method: n.method || "GET",
          headers: n.headers || {},
          body: n.body ? JSON.stringify(n.body) : undefined,
          timeout: 20000
        });
        const text = await resp.text();
        logs.push({ idx: i, status: "ok", statusCode: resp.status, body: text.substring(0, 5000) });
      } else if (n.type === "delay") {
        const ms = n.ms || 1000;
        await new Promise(r => setTimeout(r, ms));
        logs.push({ idx: i, status: "ok", info: `waited ${ms}ms` });
      } else {
        logs.push({ idx: i, status: "skipped", reason: "unknown node type" });
      }
    } catch (err) {
      logs.push({ idx: i, status: "error", error: err.message });
      // stop on error (you can change to continue)
      break;
    }
  }

  return { workflowId: workflow.id, logs };
}

module.exports = { runWorkflow };
'@ | Out-File -FilePath (Join-Path $root "server\runner.js") -Encoding UTF8

# renderer/index.html
@'
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>Desktop Workflow Starter</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 12px; }
    .col { display: inline-block; vertical-align: top; margin-right: 12px; }
    textarea { width: 600px; height: 300px; }
    .list { width: 300px; max-height: 700px; overflow:auto; border:1px solid #ddd; padding:8px; }
    button { margin: 4px 0; }
    pre { max-height: 300px; overflow:auto; background:#f8f8f8; padding:8px; border:1px solid #eee; }
  </style>
</head>
<body>
  <h1>Desktop Workflow Starter</h1>
  <div class="col list">
    <h3>Workflows</h3>
    <div id="workflows"></div>
    <button id="refresh">Refresh</button>
    <button id="new">New Example Workflow</button>
  </div>

  <div class="col">
    <h3 id="wfTitle">Editor</h3>
    <input id="wfId" placeholder="id (optional)" style="width:600px" />
    <br /><input id="wfName" placeholder="name" style="width:600px" />
    <br />
    <label>Nodes (JSON array)</label>
    <br />
    <textarea id="nodesJson">[]</textarea>
    <br />
    <button id="save">Save</button>
    <button id="run">Run</button>
    <h4>Result</h4>
    <pre id="result">No runs yet</pre>
  </div>

<script>
  async function api(path, opts) {
    const res = await fetch('/api' + path, opts);
    return res.json();
  }

  async function refresh() {
    const r = await api('/workflows');
    const cont = document.getElementById('workflows');
    cont.innerHTML = '';
    (r.workflows || []).forEach(w => {
      const el = document.createElement('div');
      el.style.borderBottom = '1px solid #eee';
      el.style.padding = '6px 0';
      el.innerHTML = '<b>' + (w.name || '') + '</b><br/>' + (w.id || '');
      el.onclick = () => loadWorkflow(w.id);
      cont.appendChild(el);
    });
  }

  async function loadWorkflow(id) {
    const r = await api('/workflows');
    const wf = (r.workflows || []).find(x => x.id === id);
    if (!wf) return;
    document.getElementById('wfId').value = wf.id;
    document.getElementById('wfName').value = wf.name;
    document.getElementById('nodesJson').value = JSON.stringify(wf.nodes || [], null, 2);
    document.getElementById('wfTitle').innerText = 'Editor — ' + wf.name;
  }

  async function saveWorkflow() {
    let id = document.getElementById('wfId').value.trim();
    const name = document.getElementById('wfName').value.trim();
    let nodes;
    try {
      nodes = JSON.parse(document.getElementById('nodesJson').value);
    } catch (err) {
      alert('Invalid nodes JSON: ' + err.message);
      return;
    }
    const payload = { id: id || undefined, name, nodes };
    const r = await api('/workflows', { method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify(payload) });
    if (r.ok) {
      alert('Saved');
      refresh();
      if (!id) {
        document.getElementById('wfId').value = r.workflow.id;
      }
    } else {
      alert('Error: ' + r.error);
    }
  }

  async function runWorkflow() {
    const id = document.getElementById('wfId').value.trim();
    if (!id) { alert('No workflow id set'); return; }
    document.getElementById('result').innerText = 'Running...';
    const r = await api('/run/' + encodeURIComponent(id), { method:'POST' });
    if (r.ok) {
      document.getElementById('result').innerText = JSON.stringify(r.result, null, 2);
    } else {
      document.getElementById('result').innerText = 'Error: ' + r.error;
    }
  }

  document.getElementById('refresh').onclick = refresh;
  document.getElementById('save').onclick = saveWorkflow;
  document.getElementById('run').onclick = runWorkflow;
  document.getElementById('new').onclick = () => {
    document.getElementById('wfId').value = '';
    document.getElementById('wfName').value = 'Example HTTP GET';
    document.getElementById('nodesJson').value = JSON.stringify([
      { "type": "httpRequest", "method": "GET", "url": "https://httpbin.org/get" },
      { "type": "delay", "ms": 500 },
      { "type": "httpRequest", "method": "GET", "url": "https://httpbin.org/uuid" }
    ], null, 2);
  };

  // initial refresh
  refresh();
</script>
</body>
</html>
'@ | Out-File -FilePath (Join-Path $root "renderer\index.html") -Encoding UTF8

# README.md
@'
# Desktop Workflow Starter (Electron + local Express)

- Minimal prototype: Electron loads an embedded Express server that serves a small UI and the workflow API.
- Workflows persisted to SQLite at ./data/workflows.db.
- Example node types: httpRequest, delay.
- Credentials are stored using keytar via /api/credentials endpoints.

Run locally (Windows):
1) npm install
2) npm start

Build (Windows NSIS installer):
1) npm install --production=false
2) npm run build

Note: For Windows code signing and SmartScreen avoidance, obtain a Windows code signing certificate and configure electron-builder accordingly.

Security & Next Steps:
- This is a bare prototype. Do not run untrusted workflow "script" nodes that execute arbitrary code.
- Add worker process isolation, resource limits, OAuth device-flow helpers, and optional tunneling (ngrok) for inbound webhooks.
- Replace the simple textarea editor with a proper flow editor (React + drag/drop) and add node plugin system.
'@ | Out-File -FilePath (Join-Path $root "README.md") -Encoding UTF8

# create ZIP
$zipPath = Join-Path $PWD "desktop-workflow-starter.zip"
If (Test-Path $zipPath) { Remove-Item $zipPath -Force }
Compress-Archive -Path $root\* -DestinationPath $zipPath -Force

Write-Host "Created $zipPath"# Desktop-workflow-starter