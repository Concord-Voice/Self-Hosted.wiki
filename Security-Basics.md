Do these before you invite anyone.

1. **Use Let's Encrypt** or a certificate your users already trust. See [TLS certificates](https://github.com/Concord-Voice/Self-Hosted/wiki/TLS-Certificates).
2. **Open only the listed ports.** See [Planning your server](https://github.com/Concord-Voice/Self-Hosted/wiki/Planning-Your-Server#firewall). Then check from outside your network that nothing else answers.
3. **Protect the `.env` file.** It holds your database password and any storage keys. Keep it at `0600` and out of backups that other people can read.
4. **Keep Docker current.** Docker Engine 29.8.2 is the floor because older versions have known security bugs that affect this stack.
5. **Lock down SSH.** Use keys, not passwords, and turn off root login.
6. **Back up the database and storage volumes**, and test a restore before you need one.
7. **Watch the security-event log.** The control plane will not start without it, for good reason.

Found a security problem in the server? Email security@concordvoice.com. Do not open a public issue for it.
