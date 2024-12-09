### Setting Up the Environment Variables for the Stack

To use this stack, you need to configure your `.env` file to provide the required environment variables. Follow these steps carefully:

---

### **1. Open the `.env` File**

Locate the `.env` file in your repository and open it in your preferred text editor:
```bash
nano .env
```

---

### **2. Configure the Time Zone**

1. Find the line:
   ```bash
   TZ=Etc/UTC
   ```

2. Replace `Etc/UTC` with your desired time zone.  
   - You can find your time zone in this [list of time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List).
   - Example for Eastern Time:
     ```bash
     TZ=America/New_York
     ```

---

### **3. Set Your User and Group IDs**

1. Locate these lines:
   ```bash
   PUID=1000
   PGID=1000
   ```

2. Replace `1000` with your user ID (PUID) and group ID (PGID).  
   - On Linux, run the following command to find these values:
     ```bash
     id
     ```
   - The output will look something like this:
     ```bash
     uid=1001(your-username) gid=1001(your-group)
     ```
     - Use the `uid` value for `PUID`.
     - Use the `gid` value for `PGID`.

   - Example:
     ```bash
     PUID=1001
     PGID=1001
     ```

---

### **4. Configure Directories**

Locate these lines in the `.env` file and update them to point to your desired directories:

- **APPDATA:** Path for storing configuration files for all services.
  ```bash
  APPDATA=/path/to/appdata
  ```

  Example:
  ```bash
  APPDATA=/srv/docker/appdata
  ```

- **DOWNLOADS_PATH:** Path for storing downloaded files.
  ```bash
  DOWNLOADS_PATH=/path/to/downloads
  ```

  Example:
  ```bash
  DOWNLOADS_PATH=/srv/media/downloads
  ```

- **MEDIA_PATH:** Path for storing your media (e.g., movies, TV shows, books).
  ```bash
  MEDIA_PATH=/path/to/media
  ```

  Example:
  ```bash
  MEDIA_PATH=/srv/media/library
  ```

- **USERS_PATH:** (Optional) Separate directory for storing user data.
  ```bash
  USERS_PATH=/path/to/users
  ```

  Example:
  ```bash
  USERS_PATH=/srv/media/users
  ```

---

### **5. Save the Changes**

Save and close the `.env` file:
- For Nano: Press `Ctrl + O`, `Enter` to save, then `Ctrl + X` to exit.

---

### **6. Copy the Preconfigured `appdata` Files**

Copy the `appdata` folder from the repository to the path specified in the `APPDATA` variable:
```bash
cp -r /path/to/repo/appdata /srv/docker/appdata
```

---

### **7. Start the Docker Stack**

Run the Docker stack to initialize all containers:
```bash
docker-compose up -d
```

---

### **Next Steps**

- After the stack is running, proceed to configure the individual containers (e.g., setting up Emby, Radarr, Sonarr, etc.).
- Additional options in the `.env` file, such as domain configuration, can be set up later when transitioning to SWAG for domain access.

This process ensures your environment is correctly configured for the first run.