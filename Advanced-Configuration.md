# ⚙️ Advanced Configuration

### 🗄️ Database (MySQL)
To use MySQL, edit your `config.yml`. If disabled, GPFT uses local YAML storage (`data.yml`).
```yaml
mysql:
  enabled: true
  host: 'localhost'
  port: '3306'
  database: 'gpft_db'
  username: 'root'
  password: 'yourpassword'
