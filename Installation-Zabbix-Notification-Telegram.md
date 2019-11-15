
`cd /usr/lib/zabbix/alertscripts/`

`git clone https://github.com/xxsokolov/Zabbix-Notification-Telegram.git .`

`mv zbxTelegram_config.example.py zbxTelegram_config.py`

`chown zabbix:zabbix zbxTelegram_files`

`python3 -m venv venv` or `virtualenv venv --python=python3`

`source venv/bin/activate`

`pip install -r .requirements`

`deactivate`

`chmod +x zbxTelegram.py`

Редактируем конфигурационный файл (основные поля **tg_proxy_server, tg_token zabbix_api_url, zabbix_api_login,zabbix_api_pass** )
`vim zbxTelegram_config.py`