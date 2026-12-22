# Userscript: Refined GitHub Last Read

> [!WARNING]
> **This userscript is deprecated.** It has been consolidated into [Anthony's Refined GitHub Userscript](https://github.com/antfu/refined-github-userscript).
>
> Please uninstall this script and install the new combined userscript instead:
> - **Repository**: https://github.com/antfu/refined-github-userscript
> - **1-Click Install**: [Install `index.user.js`](https://raw.githubusercontent.com/antfu/refined-github-userscript/main/index.user.js)
>
> Existing options and storage (`last-read-auto-scroll` and `refined-github-last-read:*`) are preserved automatically.

Show the last read position of issues and pull requests in GitHub.

[Install on Greasyfork](https://greasyfork.org/en/scripts/519044-refined-github-last-read)

<img width="890" alt="Screenshot 2024-11-27 at 20 55 26" src="https://github.com/user-attachments/assets/c024323d-59b8-447e-a88c-029d147a0e4f">

## Usage

### Configurations

You should be able to see and change some options in your Tampermonkey dashboard.

### Clear Storage

Run the following code under `github.com` in the console to clear the storage:

```js
function clear() {
  for (const key in localStorage) {
    if (key.startsWith(`refined-github-last-read:`))
      localStorage.removeItem(key)
  }
}
```

## Sponsors

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/antfu/static/sponsors.svg">
    <img src='https://cdn.jsdelivr.net/gh/antfu/static/sponsors.svg'/>
  </a>
</p>

## License

[MIT](./LICENSE) License © 2023 [Anthony Fu](https://github.com/antfu)
