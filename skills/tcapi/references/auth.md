# Configuring TCCLI (Credentials)

**Recommended: browser-based authorization login** — no need to manually enter SecretId/SecretKey; credentials are written locally after a successful login.

```sh
tccli auth login
```

When executed, TCCLI starts a temporary local port and prints an OAuth authorization link; it usually also opens the link in the default browser automatically. After the user completes login and authorization in the browser, Tencent Cloud calls back to that local port; TCCLI receives the callback, writes the credentials, and exits. If the browser does not open automatically, copy the link printed in the terminal into a browser. On success you will see a message like "login successful, key credentials written to: ..." — verify with `tccli cvm DescribeRegions`.

**Agent scenarios**: when an agent runs `tccli auth login` via a tool, the command **blocks** until the user completes the browser login (or it times out). The agent should clearly tell the user: "Open the authorization link shown in the terminal/tool output in your browser and complete the login; the command will finish automatically afterwards."

**Multiple accounts & logout**

- The default account's credentials are stored in `default.credential`. To use a named account: `tccli auth login --profile user1`, which writes credentials to `user1.credential`.
- Log out of the default account: `tccli auth logout`; log out of a named account: `tccli auth logout --profile user1`.
