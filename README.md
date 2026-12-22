# mcp-remote

Connect a stdio-only MCP client to a remote MCP server over HTTPS. This fork
supports unattended reconnects with existing authorization.

## Use this checkout

Build with Node.js and the pnpm version pinned in [package.json](package.json):

```sh
pnpm install --frozen-lockfile
pnpm build
```

In your MCP client's stdio configuration, set the command to `node` and pass
the absolute path to `dist/proxy.js` and your server's HTTPS URL as arguments.
Open the client and complete the server's OAuth sign-in when prompted.

For an unattended process, add `--no-interactive-auth` after signing in with
the same server and client configuration. If it needs consent again, sign in
interactively before restarting the unattended process.

[Client configuration and troubleshooting](https://github.com/rcjng/mcp-remote/blob/373f7320f6afd1fdb00e0168826a3cea99102241/README.md)
