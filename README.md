<div align="center">

# Forgery Lens

**Inspect a document image for suspected edits.** Choose a detector, follow the queued request and inspect the localization mask when the model provides one.

[Model guide](#choose-a-model) · [Run locally](#run-locally) · [Configuration](docs/guide.md) · [API](backend/main.py)

</div>

## From image to prediction

```mermaid
flowchart LR
    A[React upload] --> B[FastAPI queue]
    B --> C[Inference service]
    C --> D[Prediction]
    C --> E[Optional mask]
```

The [frontend](frontend/src/api.js) submits an image and polls for its task ID. The [result panel](frontend/src/components/ResultPanel.jsx) combines the returned label with any available explanation or overlay. Treat the result as a lead for review.

## Choose a model

| Adapter | Output | Explanation |
| --- | --- | --- |
| [DINOv2 + CNN](inference/models/dino_cnn.py) | Classification and pixel mask | Template |
| [FakeShield](inference/models/fakeshield.py) | Classification and SAM mask | Generated text |
| [RIGID](inference/models/rigid.py) | Classification | Template |
| [WaRPAD](inference/models/warpad.py) | Classification | Template |

## Run locally

Start with the API on Python 3.10+. This checks that the service responds before you prepare model weights or a GPU host.

```bash
git clone https://github.com/EthyleneC2H4/forgery-lens.git
cd forgery-lens/backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

```console
$ curl http://127.0.0.1:8000/api/health
{"status":"ok"}
```

The health response covers the API only. To process images, follow the [three-service setup](docs/guide.md#getting-started). Update the machine-specific paths in [inference/config.py](inference/config.py) first.

| Component | Default address | Notes |
| --- | --- | --- |
| Web UI | `localhost:5173` | [Vite](frontend/vite.config.js) proxies API requests to the backend. |
| Backend | `localhost:8000` | `POST /api/submit` accepts `file` and `model`. The upload limit is 20 MiB. |
| Inference | `localhost:8081` | [Model server](inference/main.py) runs separately from the UI and backend. |

[DCIC project setup](docs/guide.md) · [Task queue](backend/task_queue.py) · [License note](docs/guide.md#license-note)
