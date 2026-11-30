Do these before you invite anyone.

1. **Use Let's Encrypt** or a certificate your users already trust. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
2. **Open only the listed ports.** See [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall). Then check from outside your network that nothing else answers.
3. **Protect the `.env` file.** It holds your database password and any storage keys. Keep it at mode `0600`. Encrypt every backup that contains it. [Configuration and secrets](https://github.com/Concord-Voice/Self-Hosted/wiki/Configuration-and-Secrets)
4. **Keep Docker current.** The current installer requires Engine 29.8.2 or newer.
5. **Lock down SSH.** Use keys, not passwords, and turn off root login.
6. **Test a restore on an isolated host.** Include the bucket in your recovery plan if you use external storage. [Backups and recovery](https://github.com/Concord-Voice/Self-Hosted/wiki/Backups-and-Recovery)
7. **Watch the security-event log.** The control plane will not start without it, for good reason.

Found a security problem in the server? Email security@concordvoice.com. Do not open a public issue for it.
