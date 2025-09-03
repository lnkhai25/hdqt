# 2510000 Clone

This is a clean clone of your project **2510000-master**, identical in source files but with heavy folders removed (e.g. `node_modules`, build caches).

## How to run (Windows / macOS / Linux)

1. Open a terminal **inside this folder** (make sure the path shows this directory).
2. Install dependencies:
   ```
   npm install
   ```
3. Start the dev server:
   ```
   npm run dev
   ```
4. If you still see `ENOENT: could not read package.json`, it usually means you're running the command **in the wrong folder**. 
   Ensure your terminal path includes this folder and that `package.json` is present next to it.

## Common fixes

- If `npm` is not found, install Node.js (LTS) from nodejs.org, then re-open your terminal.
- If ports are in use, stop the previous process or change the port in your configuration.

---

This clone was prepared automatically to mirror your project structure.
