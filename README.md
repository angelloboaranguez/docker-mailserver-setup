# Docker Mailserver Setup 📬

A full-stack but simple and ready-to-use mail server based on `docker-mailserver` and pre-configured to work behind an [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) with [Let's Encrypt](https://letsencrypt.org/) certificates. It includes essential features like Antivirus (ClamAV), Spam Filter (SpamAssassin), Fail2Ban, and SSL support via [Let's Encrypt](https://letsencrypt.org/).

## 🚀 Features

- **Standard Protocols**: SMTP, IMAP, POP3, and ESMTP (TLS).
- **Security**: Fail2Ban, Spoof Protection, and SSL/TLS.
- **Content Filtering**: Integrated SpamAssassin and ClamAV.
- **Persistence**: Volumes mapped for mail data, states, and logs.
- **Networking**: Pre-configured to work behind an `nginx-network`.

## 🛠️ Prerequisites

- Docker and Docker Compose installed.
- An existing Docker network named `nginx-network` (or modify the `docker-compose.yml`).
- SSL Certificates (Let's Encrypt) located in the path specified in volumes.

## 📦 Setup & Installation

1.  **Clone this repository**:
    ```bash
    git clone https://github.com/angelloboaranguez/docker-mailserver-setup
    cd docker-mailserver-setup
    ```

2.  **Configure environment variables**:
    Create a `.env` file or export the following variables:
    - `HOSTNAME`: Your mail server hostname (e.g., mail).
    - `DOMAINNAME`: Your domain (e.g., example.com).
    - `POSTMASTER_ADDRESS`: Admin email address.

3.  **Deployment**:
    Run the server using Docker Compose:
    ```bash
    docker-compose up -d
    ```

## 🔧 Configuration Details

- **Volumes**: Data is stored locally in `./docker-data/dms/` to ensure persistence across container restarts.
- **Logs**: Located in `./docker-data/dms/mail-logs/` for easy debugging.
- **Security**: The container requires `NET_ADMIN` capability for Fail2Ban to manage firewall rules correctly.

## 🧰 Management Script (`setup.sh`)

The repository includes a powerful helper script `setup.sh` that acts as a wrapper for managing your mail server directly from the host, without needing to manually type long Docker commands.

### Usage Syntax
```bash
./setup.sh [OPTIONS] <COMMAND> [ARGUMENTS]
```

### Common Commands
- **Add an email account**:
  ```bash
  ./setup.sh email add user@example.com password
  ```
- **List accounts**:
  ```bash
  ./setup.sh email list
  ```
- **Alias management**:
  ```bash
  ./setup.sh alias add postmaster@example.com admin@example.com
  ```
- **DKIM Generation**:
  ```bash
  ./setup.sh config dkim domain 'example.com'
  ```

### Script Options
When executing the script, you can use these flags to adjust how it interacts with your environment:

| Option | Description |
| :--- | :--- |
| `-c <NAME>` | Specify the **container name** (default: `docker-mailserver`). |
| `-p <PATH>` | Provide a custom **local path** for the config folder (if no container is running). |
| `-i <IMAGE>` | Use a specific **Docker image** name. |
| `-z` or `-Z` | Adjust **SELinux** permissions for bind mounts (shared or private). |
| `-R` | Enable **Podman rootless** mode support. |

### How it works
The script is intelligent:
1. It first checks if a `docker-mailserver` container is **already running** and executes the command inside it.
2. If **no container** is found, it starts a temporary instance using your local `./config` or `./docker-data/dms/config` to apply the changes.
3. It automatically detects if you are using **Docker** or **Podman**.

> [!TIP]
> Use `./setup.sh help` to see the full list of available internal commands provided by the `docker-mailserver` suite.

## 🛡️ Healthcheck

The container includes a healthcheck that monitors the SMTP port (25). You can check the status with:
```bash
docker ps --filter name=docker-mailserver
```

## 📜 License

This project is open-source. Please check the `docker-mailserver` documentation for more advanced configuration options.
