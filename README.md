# MediaMTX Player

Simple interface to help playback recordings made in https://github.com/bluenviron/mediamtx.

## Domain Setup

The player supports both IP addresses and domain names for connecting to MediaMTX instances. Here's how to configure them:

### IP Address

When using an IP address, ports are automatically appended:
- Port 9997 (API): `192.168.1.10:9997`
- Port 9996 (Playback): `192.168.1.10:9996`

Example: Enter `192.168.1.10` in the Device field.

### Domain Name

When using a domain name, no ports are appended to the URL. The domain must be properly configured in your DNS or hosts file.

#### Port 9997 (API)
- Domain: `mediamtx.example.com` → `https://mediamtx.example.com/v3/config/paths/list`

#### Port 9996 (Playback)
For port 9996, the first subdomain is automatically modified by appending `2`:
- Domain: `mediamtx.example.com` → `https://mediamtx2.example.com/list`

**Example DNS Configuration:**
```
mediamtx.example.com    A    192.168.1.10
mediamtx2.example.com   A    192.168.1.10
```

Both subdomains point to the same IP, but your MediaMTX server needs to be configured to handle both domain names listening on different ports (9997 and 9996).

### localhost

You can also use `localhost` which behaves like a domain (no ports appended):
- Port 9997: `http://localhost/v3/config/paths/list`
- Port 9996: `http://localhost2/list`

## Protocol Selection

Select HTTP or HTTPS based on how your MediaMTX instance is configured.
