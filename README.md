
<p align="center">
  <img src="https://i.imgur.com/4VSdt3V.gif" width="50%"/>
</p>

# <3

PinkBox is a containerised self hostable encrypted file web manager built with a blackbox philosophy, PinkBox encrypts all files, metadata, and user data using **ChaCha20-Poly1305** encryption (`PBX2`), **Argon2id** for credential hashing, **HMAC-SHA256** for blind indexing, and a reverse proxy server with an encrypted auditing system. 

PinkBox also features embedded encrypted media previews and customisable file sharing.


![pinkbox]( https://i.imgur.com/nfm0b1H.png )
![pinkbox2](https://i.imgur.com/1anqrgE.png)

You can access PinkBox [here](https://vault.trashisland.online/).

## Prerequisites
- Docker/Docker Compose v2
- Node.js 18+
- OpenSSL

## Build 
1. Clone the repo locallu
```bash
git clone https://github.com/jazz-club/filemanager
cd filemanager
```
2. Run setup.js to generate a self signed TLS keypair, under `/nginx/certs/` and randomise session secrets for the `.env` variables. 
You can use the `--force` flag to regenerate secrets and `--production` to use CA provisioned certs, you should also edit the passwords in `.env`
```bash
node setup.js
```

2.5 You can manually regenerate certs as well.
- **Linux**:
  ```bash
  chmod +x nginx/generate-certs.sh
  ./nginx/generate-certs.sh
  ```
- **Windows**:
  ```powershell
  .\nginx\generate-certs.ps1
  ```

3. Docker build

```bash
docker compose up -d --build
```

4. Access the site
You can access the site on your local machines port `7272`, i.e., by visiting `https://localhost:7272/`, this port can be changed in the `docker-compose.yml` file.

## Rest API

All endpoints require a valid session cookie and a valid CSRF token header.

### `/api/auth`
- `GET /api/auth/csrf`: Retrieve CSRF token
- `GET /api/auth/registration-status`: Checks admin account registration status
- `POST /api/auth/register`: Register endpoint for new accounts
- `POST /api/auth/login`: Standard login endpoint
- `POST /api/auth/logout`: Clears session and logout
- `POST /api/auth/change-password`: Update an account password
- `DELETE /api/auth/account`: Wipes an account and all metadata, can be authenticated using password or an admin token

### `/api/files`
- `GET /api/files`: Lists files either `folderID` or `all`
- `POST /api/files`: File upload endpoint
- `GET /api/files/:id`: Decryption endpoint
- `GET /api/files/:id/metadata`: MinIO MD retrieval endpoint
- `GET /api/files/:id/preview`: Preview endpoint for the custom player and minipill player
- `PATCH /api/files/:id/rename`: Rename an object
- `PATCH /api/files/:id/move`: Move a file or directory
- `DELETE /api/files/:id`: File deletion
- `POST /api/files/batch/delete`: Batch deletion requiring `folderId`
- `POST /api/files/batch/move`: Batch move requiring `folderId` or a selection of object IDs
- `POST /api/files/batch/download-zip`: Archiver endpoint
- `GET /api/files/folder/:id/download`: Archiver endpoint
- `GET /api/files/export/all`: Archiver endpoint
- `GET /api/files/stats/usage`: MinIO DB sorted by MIME types

### /api/folders`
- `GET /api/folders`: Lists all folders
- `POST /api/folders`: Folder creation endpoint requiring a `parentId`
- `GET /api/folders/:id/breadcrumbs`: Folder hierachy endpoint
- `PATCH /api/folders/:id/rename`: Folder rename
- `PATCH /api/folders/:id/color`: Folder labels, overwrites
- `PATCH /api/folders/:id/move`: Folder move requiring `parentId`
- `DELETE /api/folders/:id`: Folder deletion endpoint (-r)

### `/api/admin`
- `POST /api/admin/login`: Admin signon
- `GET /api/admin/me`: Admin permission flow; TODO
- `POST /api/admin/logout`: Clears admin session
- `GET /api/admin/stats`: Retrieves basic telemetry 
- `GET /api/admin/settings`: Global registration settings
- `PATCH /api/admin/settings`: Global registration toggle
- `GET /api/admin/users`: Enumerates hashed db metrics
- `DELETE /api/admin/users/:id`: Administrative account deletion (needs to be logged separately)

# Env


| Variable | Description | Default |
| ----------- | ----------- | ----------- |
| `NODE_ENV` | Current working environment | `development` |
| `SESSION_SECRET` | 256-bit pseudorandom key| 64chr Hex |
| `ENCRYPTION_SALT` | HMAC-SHA256 pseudonymization | 32chr Hex |
| `DATABASE_URL` | PostgreSQL DB URI| `postgres://vault:password@postgres:5432/vault` |
| `POSTGRES_USER` | PostgreSQL username | `vault` |
| `POSTGRES_PASSWORD`| PostgreSQL password | - |
| `POSTGRES_DB` | PostgreSQL db name | `vault` |
| `MINIO_ENDPOINT` | MinIO internal hostname | `minio` |
| `MINIO_PORT` | MinIO port | `9000` |
| `MINIO_ACCESS_KEY` | MinIO username | `pinkbox_admin` |
| `MINIO_SECRET_KEY` | MinIO password | - |
| `MINIO_BUCKET` | MinIO bucket name| `encrypted-files` |
| `ADMIN_USERNAME` | Admin username | `admin` |
| `ADMIN_PASSWORD` | Admin passowrd | `admin` |
