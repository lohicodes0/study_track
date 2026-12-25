# STUDY TRACK for Vercel

This package includes the HTML/CSS interface, JavaScript middleware, and the C backend compiled to WebAssembly.

The landing page is at the site root. Its dashboard buttons open `dashboard.html`, and the dashboard brand returns to the landing page.

## Deploy

1. Extract the ZIP. Back up your repository, then upload the **contents** of the `study-track-fixed` folder to the project root in GitHub. Keep the folders intact. If replacing the earlier version, remove its obsolete root `server.mjs` and `api/analytics.mjs` from the deployment after backing them up.
2. Confirm that `package.json`, `vercel.json`, `scripts/build-vercel.mjs`, `vercel/analytics-entry.cjs`, `backend/analytics.mjs`, and `backend/study_backend.wasm` are present.
3. In Vercel, select the **Other** framework preset and set **Root Directory** to the folder containing `package.json`. Use the repository root if you uploaded the contents there.
4. Deploy the latest commit. The included configuration uses `npm run build`, which generates `.vercel/output` with a static landing page and a separate analytics function. Clear any old Output Directory override in the Vercel project settings.

If you keep an existing project in a subfolder, point Vercel's Root Directory at that subfolder. A redeploy of an old commit will not include newly uploaded files.

Do not upload your local `data/` folder, generated `.vercel/output`, or Windows executable. They are unnecessary for Vercel. If the site still returns 500, open the latest deployment's Runtime Logs and check the error for the failing request.

## How data is stored

The hosted version saves the workspace in the current browser's local storage. Data is specific to that browser and site address. Clearing site data removes it, and there is no cross-device synchronization. Use **Workspace settings → Export data** to download a backup.

The analytics endpoint receives subject IDs, study dates, and durations to calculate charts and streaks. It does not receive subject names, task titles, or the profile name. The C code runs through WebAssembly in a Node.js function. Temporary files used by the calculation are removed after the request.

## Test locally

On Windows, double-click **preview-landing.cmd** and open the address shown in the terminal to preview the landing page.

Use **Workspace settings → Import data** to restore a backup or move an exported workspace from the local version. Import replaces the current workspace after confirmation.

Node.js 22 is recommended.

~~~sh
npm run build
npm test
npm run preview:vercel
~~~

Open [http://127.0.0.1:3200](http://127.0.0.1:3200).

The C source is in `backend/study_backend.c`. The compiled `backend/study_backend.wasm` is included. To regenerate it after editing the C code, install Zig and run `npm run build:wasm`. Set `ZIG` to the Zig executable path if it is not on your PATH.

The original local-only server is also included in `local/server.mjs`. To use it, build the native backend with `npm run build:local` and run `npm start`. Its workspace is saved to `data/workspace.json`.
