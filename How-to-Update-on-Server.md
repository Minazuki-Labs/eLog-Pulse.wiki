# 🔄 How to Update on Server

Follow these steps to update your server with the latest code from GitHub.

[← Back to Home](Home)

---

### 1. Fetch from GitHub

```bash
git fetch origin
```

> [!WARNING]
> Never manually update or change the code directly in the server. Always use pull request to merge code into `main`

### 2. Restart Puma (Systemd)

Because your application runs in production under a persistent Puma process, code changes will **not** appear on your live site until you restart the application service. Restart your systemd service to pick up the code:
```bash
sudo systemctl restart elog-pulse
```

### 3. Run migration:

```bash
su - deploy
cd elog
bundle exec rails db:migrate assets:precompile
exit
```

### 4. Restart Puma service:
```bash
systemctl restart elog-pulse
```

### 5. Verify that it restarted successfully:
```bash
systemctl status elog-pulse
```