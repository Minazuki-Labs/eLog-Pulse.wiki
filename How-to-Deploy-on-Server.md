# 🚀 How to Deploy on Server

Follow these steps to set up and deploy the application on a Debian server for the first time.

[← Back to Home](Home)

---

## Step 1: Update the System and Install System Dependencies

Log into your Debian server via SSH and update your package lists:
```bash
sudo apt update && sudo apt upgrade -y
```

Install essential build tools, Git, curl, and Node.js/Yarn:
```bash
# 1. Update package lists and install essential build tools, libraries, and Git
sudo apt-get update && sudo apt-get install -y \
  autoconf \
  bison \
  patch \
  rustc \
  curl \
  g++ \
  make \
  git \
  libpq-dev \
  libssl-dev \
  libreadline-dev \
  zlib1g-dev \
  libnspr4 \
  libnss3 \
  libffi-dev \
  libyaml-dev \
  libgdbm-dev \
  libasio-dev \
  libxml2-dev \
  libxslt1-dev \
  libsqlite3-dev

# 2. Install headless browser/system dependencies (e.g., for Puppeteer, Playwright, or Chromium)
sudo apt-get install -y \
  libnspr4 \
  libnss3 \
  libatk1.0-0 \
  libatk-bridge2.0-0 \
  libcups2 \
  libdrm2 \
  libxkbcommon0 \
  libxcomposite1 \
  libxdamage1 \
  libxfixes3 \
  libxrandr2 \
  libgbm1 \
  libasound2 \
  libpango-1.0-0 \
  libcairo2

# 3. Install Node.js (LTS)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# 4. Enable Corepack / Install Yarn
sudo corepack enable
```

---

## Step 2: Install PostgreSQL

Install PostgreSQL and its client libraries:
```bash
sudo apt install -y postgresql postgresql-contrib
```

Start and enable PostgreSQL:
```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

Switch to the `postgres` system user to create a database user and database for your production app:
```bash
sudo -u postgres psql
```

Inside the PostgreSQL prompt, create a database user and database matching your `config/database.yml` production settings:
```sql
CREATE USER <your_db_user> WITH PASSWORD '<your_db_password>';
CREATE DATABASE <your_db_name> OWNER <your_db_user>;
GRANT ALL PRIVILEGES ON DATABASE <your_db_name> TO <your_db_user>;
\q
```

---

## Step 3: Install Ruby (via rbenv or apt)

While you can install Ruby via `apt`, using **rbenv** is recommended to manage Ruby versions cleanly.

1. **Clone rbenv for a deployment user:**
> It's best practice to run your Rails app under a dedicated non-root user, e.g., `deploy`
```bash
# Clone rbenv and ruby-build
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source ~/.bashrc

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
```

2. **Install the desired Ruby version:**:
```bash
rbenv install 4.0.10
rbenv global 4.0.10
ruby -v
```

3. **Install Bundler:**
```bash
gem install bundler
```

---

## Step 4: Clone and Configure the Application

1. **Clone your repository:**
```bash
git clone https://github.com/Minazuki-Labs/eLog-Pulse.git elog
cd elog
```

2. **Install Ruby Gems:**
```bash
bundle config set --local deployment 'true'
bundle config set --local without 'development test'
bundle install
```

3. **Generate Secret Key:**
```bash
bundle exec rails secret
# This will output a long, secure random hexadecimal string (e.g., 8f7b3c...).
```

4. **Open your shell profile file:**
```bash
nano ~/.bashrc
```

5. **Scroll to the very bottom and add your production environment variables:**
```bash
export RAILS_ENV=production
export SECRET_KEY_BASE="<your_secret_key>"
export DB_HOST=127.0.0.1
export DB_USERNAME=<your_db_user>
export DB_PASSWORD=<your_db_password>
export DB_NAME=<your_db_name>
```

6. **Save, exit, and reload your shell:**
```bash
source ~/.bashrc
```

7. **Prepare the Database and Compile Assets:**
```bash
bundle exec rails db:drop db:create db:schema:load
bundle exec rails assets:precompile
```

8. **Open Rails console:**
```bash
bundle exec rails c
```

9. **Create Admin Account:**
```ruby
User.create!(username: "admin", name: "Admin", password: "<password>", password_confirmation: "<password>", role: :admin)
AppConfig.group_email = "<your_group_email>"
```

---

## Step 5: Configure Puma as a Systemd Service

To keep your Rails app running in the background and restart it automatically upon server reboots, set up a Systemd service for Puma.

1. **Create a systemd service file:**
```bash
sudo nano /etc/systemd/system/elog-pulse.service
```

2. **Paste the following configuration:**
```ini
[Unit]
Description=Puma Rails Application (eLog-Pulse)
After=network.target postgresql.service

[Service]
Type=simple
User=deploy
WorkingDirectory=<path_to_the_repo>
Environment=RAILS_ENV=production
Environment=RACK_ENV=production
Environment=SECRET_KEY_BASE=<your_secret_key>
Environment=SMTP_ADDRESS=<your_email>
Environment=SMTP_PORT=4<your_port>
Environment=SMTP_DOMAIN=<your_domain>
Environment=SMTP_USERNAME=<your_mailer_username>
Environment=SMTP_PASSWORD=<your_mailer_password>
ExecStart=/home/deploy/.rbenv/shims/bundle exec puma -C config/puma.rb
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

3. **Reload systemd, start, and enable the service:**
```bash
sudo systemctl daemon-reload
sudo systemctl start elog-pulse
sudo systemctl enable elog-pulse
```

4. **Check the status to ensure it's running smoothly:**
```bash
sudo systemctl status elog-pulse
```

---

## Step 6: Configure Nginx as a Reverse Proxy

Nginx will handle incoming HTTP/HTTPS requests and forward them to your Puma server (which typically runs on a UNIX socket or TCP port like `3000`).

1. **Install Nginx:**
```bash
sudo apt install -y nginx
```

2. **Create an Nginx server block:**
```bash
sudo nano /etc/nginx/sites-available/elog-pulse
```

3. **Add the configuration:**
```nginx
upstream puma_elog_pulse {
    server unix:/home/deploy/elog/tmp/sockets/puma.sock fail_timeout=0;
}

server {
    listen 3000;
    server_name <your_domain_name> www.<your_domain_name>;

    root /home/deploy/elog/public;

    try_files $uri/index.html $uri @puma;

    location @puma {
        proxy_pass http://puma_elog_pulse;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    # Serve static files directly with caching headers if desired
    location ~* ^/assets/ {
        expires max;
        add_header Cache-Control "public, immutable";
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 10M;
    keepalive_timeout 10;
}
```

4. **Enable the site and restart Nginx:**
```bash
sudo chmod +x /home/deploy
sudo chmod +x /home/deploy/elog
sudo chmod -R 755 /home/deploy/elog/public
sudo chmod -R 775 /home/deploy/elog/tmp

sudo rm /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/elog-pulse /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

sudo systemctl status elog-pulse
sudo systemctl status nginx
```

---

## Step 7: Secure with SSL (Optional but Recommended)

Install Certbot to secure your application with a free Let's Encrypt SSL certificate:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d <your_domain_name> -d www.<your_domain_name>
```

Certbot will automatically modify your Nginx configuration to enforce HTTPS. Your Rails application with PostgreSQL is now fully deployed and ready for production!

---

## View Server Log
```bash
tail -f log/production.log
```
