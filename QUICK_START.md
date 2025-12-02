# Quick Start Guide

## Project Status

✅ **Backend**: Running on http://localhost:8000
✅ **Frontend**: Running on http://localhost:5173  
⏳ **ML Service**: Starting on http://localhost:8001 (may take a few minutes for dependencies)

## Access the Application

Open your browser and navigate to: **http://localhost:5173**

## Download Datasets

To train the model with real HAM10000 data, download these datasets:

1. **Metadata**: https://www.kaggle.com/datasets/kiaskhoshdast/ham10000-metadatacsv
2. **Images**: https://www.kaggle.com/datasets/nightfury007/ham10000-isic2018-raw

### Using Kaggle CLI (if configured):

```powershell
.\scripts\download_datasets.ps1
```

### Manual Download:

1. Download both datasets from Kaggle
2. Extract metadata CSV to: `data/train/HAM10000_metadata.csv`
3. Extract images to: `data/ham_images/` (should contain files like `ISIC_*.jpg`)

### Train Model (after datasets are downloaded):

```powershell
.\scripts\train_ham_auto.ps1
```

Or manually:
```powershell
.\.venv\Scripts\Activate.ps1
python ml_service\train_ham.py --metadata-csv data\train\HAM10000_metadata.csv --images-dir data\ham_images --epochs 8 --batch-size 16 --lr 1e-3 --out ml_service\model_weights.pth
```

## Service URLs

- **Frontend**: http://localhost:5173
- **Backend**: http://localhost:8000/health
- **ML Service**: http://localhost:8001/health

## Restart Services

Use `.\scripts\restart_all.ps1` to restart all services.

## Notes

- The app works without training (uses random weights for demo)
- For meaningful predictions, train the model first with the HAM10000 datasets
- MongoDB is optional - the backend falls back to in-memory storage if MongoDB isn't available


