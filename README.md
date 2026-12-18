# SmartYoga AI — Backend API & IoT Telemetry Service

Lightweight **Node.js & Express** backend service for **SmartYoga AI**, providing IoT smart mat telemetry ingestion, yoga practice session journaling, longitudinal analytics, and the 9-asana biomechanical registry.

---

## Tech Stack

- **Runtime:** Node.js (`>=18.0.0`)
- **Framework:** Express 4
- **Middleware:** CORS, dotenv

---

## API Endpoints

### Health & Status
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Service root & API index |
| `GET` | `/health` | Service health status, uptime, and memory usage |

### Smart Mat IoT Telemetry
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/mat/status` | Current 6-channel pressure matrix & symmetry load |
| `POST` | `/api/mat/telemetry` | Ingest 6-channel sensor packet (`p1`–`p6`) from ESP32 |
| `POST` | `/api/mat/simulate` | Simulate mat load (`balanced`, `left_heavy`, `right_heavy`) |
| `POST` | `/api/mat/reset` | Zero / calibrate mat readings |

### Sessions & Analytics
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/sessions` | List recorded practice sessions (supports `?poseId=`) |
| `POST` | `/api/sessions` | Record a completed yoga practice session |
| `GET` | `/api/sessions/:id` | Fetch single session details |
| `DELETE` | `/api/sessions/:id` | Delete a session record |
| `GET` | `/api/analytics/summary` | Longitudinal statistics, total minutes, and trends |

### Asana Curriculum Registry
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/poses` | Retrieve all 9 classical asanas with metadata |
| `GET` | `/api/poses/:id` | Retrieve biomechanical angle specifications |

---

## Local Development

```bash
npm install
npm start
# Server runs on http://localhost:5000
```

---

## Deployment (Render)

Pre-configured via [`render.yaml`](./render.yaml):

- **Repository:** `https://github.com/dhanashridokhe/Yogamat-backend`
- **Build Command:** `npm install`
- **Start Command:** `npm start`
- **Health Check Path:** `/health`
- **Environment Variables:** `NODE_ENV=production`, `PORT=10000`
