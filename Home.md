# OMV_Compose Wiki

Welcome to the **OMV_Compose** wiki! This guide will walk you through setting up your stack and configuring the necessary services.

---

### **Overview**
The OMV_Compose stack includes services for media management, torrenting, DNS filtering, reverse proxying, and more. While most configurations can be managed through web interfaces, some setup steps—such as environment variables, linking Prowlarr to qBittorrent, and configuring SSL with Cloudflare via SWAG—require manual file edits.

---

### **Step-by-Step Setup**

#### **1. Docker Compose Configuration**
Ensure the `docker-compose.yml` file is properly configured. It includes pre-defined setups for various services and optional configurations, such as Watchtower and Notifarr.

---

#### **2. Emby vs. Jellyfin**
Choose between **Emby** or **Jellyfin** for your media server. By default, the stack uses **Emby**. To switch to **Jellyfin**:

1. Open the `docker-compose.yml` file.
2. Find the following lines:
    ```yaml
    image: lscr.io/linuxserver/emby:latest
    #image: lscr.io/linuxserver/jellyfin:latest
    ```
3. Swap the comments to enable **Jellyfin**:
    ```yaml
    #image: lscr.io/linuxserver/emby:latest
    image: lscr.io/linuxserver/jellyfin:latest
    ```

To revert to **Emby**, switch the comments back.

---

#### **3. Optional Services: Watchtower and Notifications**
**Watchtower** updates your Docker containers automatically. Notifications can be configured with **Notifarr**, but if you prefer not to receive notifications:

1. Open the `docker-compose.yml` file.
2. Comment out these lines:
    ```yaml
    WATCHTOWER_NOTIFICATION_REPORT=true
    WATCHTOWER_NOTIFICATION_URL=generic://notifiarr.com/api/v1/notification/watchtower/${WATCHTOWER_NOTIFIARR_KEY}?template=json
    ```

Watchtower will still function without notifications.

---

#### **4. Reverse Proxy with SWAG**
If you own a registered domain with **Cloudflare**, you can configure SWAG and Cloudflare Tunnel for SSL and secure external access. If not, remove or comment out the Cloudflare Tunnel service from `docker-compose.yml`:
```yaml
cloudflared:
  container_name: cloudflared  
  image: docker.io/cloudflare/cloudflared:latest
  networks:
    omv:
      ipv4_address: 10.5.0.102 
  restart: unless-stopped
  command: tunnel run
  environment:
    - TUNNEL_TOKEN=${TUNNEL_TOKEN}
```

To enable SWAG:

1. Open `docker-compose.yml`.
2. Locate these lines:
    ```yaml
    image: lscr.io/linuxserver/swag:latest  # SWAG Docker image
    #image: lscr.io/linuxserver/nginx:latest  # NGINX Docker image for internal use only
    ```
3. Swap the comments to activate SWAG:
    ```yaml
    #image: lscr.io/linuxserver/swag:latest  # SWAG Docker image
    image: lscr.io/linuxserver/nginx:latest  # NGINX Docker image for internal use only
    ```

**SWAG Configuration:**
- Use the [SWAG documentation](https://github.com/TropicSatern36/OMV_Compose/wiki/12.-Setup-SWAG) to set up SSL certificates.

**Public Access with Cloudflare Tunnels:**
- Refer to the [Cloudflare Tunnel documentation](https://github.com/TropicSatern36/OMV_Compose/wiki/11.-Setup-Cloudflare) for external access setup.

---

### **Conclusion**
Once configured, OMV_Compose provides a versatile and powerful media management environment. Customize and expand services as needed by editing configuration files or using their web interfaces.

---

This is the **WiKi Home** page. Explore other pages for detailed instructions on specific services and configurations.