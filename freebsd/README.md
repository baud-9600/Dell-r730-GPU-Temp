# FreeBSD / local IPMI

`dell_gpu_fan_control.sh` is POSIX `sh` and works with the local `/dev/ipmi0`
device; no iDRAC network access or bash is required.

Install dependencies and files (as root):

```sh
pkg install -y python312 py312-flask py312-sqlite3 sqlite3 jq
mkdir -p /usr/local/dell-gpu-fan-control /usr/local/etc/dell-gpu-fan-control /var/db/dell_gpu_fan_control
cp -R . /usr/local/dell-gpu-fan-control/
cp freebsd/config.json.sample /usr/local/etc/dell-gpu-fan-control/config.json
chmod 600 /usr/local/etc/dell-gpu-fan-control/config.json
install -m 555 freebsd/dell-gpu-fan-control /usr/local/etc/rc.d/dell-gpu-fan-control
install -m 555 freebsd/dell-gpu-dashboard /usr/local/etc/rc.d/dell-gpu-dashboard
```

Set `idrac.interface` to `open` and leave `idrac.host` empty in
`/usr/local/etc/dell-gpu-fan-control/config.json` to use `/dev/ipmi0`.
The database lives at `/var/db/dell_gpu_fan_control/metrics.db`; the log at
`/var/log/dell_gpu_fan_control.log`.

Enable and start:

```sh
sysrc dell_gpu_fan_control_enable=YES
sysrc dell_gpu_dashboard_enable=YES
service dell-gpu-fan-control start
service dell-gpu-dashboard start
```

The dashboard listens on port `8090` by default (change `dashboard.port` in
`config.json`). The default login is `admin` / `changeme`; change it in the
settings page.
