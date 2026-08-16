# PrUn Station Trader

A browser-based Prosperous Universe station-trading scanner.

## Why this version works differently

A local `file://` page cannot reliably read FIO's API because browser cross-origin rules can block the response. This version avoids that problem:

1. GitHub Actions fetches the public FIO `/exchange/all` endpoint.
2. The fetched JSON is packaged beside the webpage.
3. GitHub Pages serves both the webpage and the JSON from the same site.
4. The browser therefore makes a normal same-origin request.

Nothing needs to run on your PC.

## Publish it

1. Create a new **public** GitHub repository.
2. Upload the contents of this folder to the repository. Make sure `.github/workflows/deploy.yml` is included.
3. Open **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **GitHub Actions**.
5. Open the **Actions** tab.
6. Open **Refresh PrUn market data and deploy** and use **Run workflow** if it has not already run from the first push.
7. After the workflow succeeds, open **Settings → Pages → Visit site**.

The workflow refreshes the public market snapshot every 10 minutes and redeploys the page. GitHub may run scheduled jobs a little later during heavy load.

No PrUn or FIO login credentials are stored in this project.
