# Installation Guide

This guide will walk you through installing and setting up Mindguard-AI on your system.

## 📋 System Requirements

### Minimum Requirements
- **OS:** Windows 10/11, macOS 10.15+, or Linux (Ubuntu 20.04+)
- **Python:** 3.8 or higher
- **RAM:** 4GB minimum (8GB recommended)
- **Storage:** 2GB free space
- **Internet:** Required for initial setup

### Recommended Requirements
- **Python:** 3.10+
- **RAM:** 16GB
- **GPU:** NVIDIA GPU with CUDA support (for faster processing)

## 🔧 Installation Methods

### Method 1: Using pip (Recommended)
```bash
# Install from PyPI (if published)
pip install mindguard-ai

# Verify installation
python -c "import mindguard; print(mindguard.__version__)"
```

### Method 2: From Source
```bash
# Clone the repository
git clone https://github.com/fabpot-glitch/Mindguard--AI-.git
cd Mindguard--AI-

# Create a virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install in development mode
pip install -e .
```

### Method 3: Using Docker
```bash
# Pull the Docker image
docker pull fabpot-glitch/mindguard-ai:latest

# Run the container
docker run -p 8000:8000 fabpot-glitch/mindguard-ai:latest
```

## 📦 Dependencies

### Core Dependencies
```
numpy>=1.21.0
pandas>=1.3.0
scikit-learn>=1.0.0
tensorflow>=2.8.0  # or pytorch>=1.10.0
requests>=2.26.0
```

### Optional Dependencies
```
flask>=2.0.0  # For web API
jupyter>=1.0.0  # For notebooks
matplotlib>=3.4.0  # For visualization
pytest>=7.0.0  # For testing
```

## ⚙️ Configuration

### 1. Environment Variables

Create a `.env` file in the project root:
```env
# API Configuration
API_KEY=your_api_key_here
API_HOST=localhost
API_PORT=8000

# Model Configuration
MODEL_PATH=./models/
MAX_BATCH_SIZE=32

# Database (if applicable)
DATABASE_URL=sqlite:///mindguard.db

# Logging
LOG_LEVEL=INFO
LOG_FILE=./logs/mindguard.log
```

### 2. Configuration File

Create `config.yaml`:
```yaml
model:
  name: "mindguard-v1"
  version: "1.0.0"
  checkpoint_path: "./models/checkpoint.pth"
  
inference:
  batch_size: 16
  max_length: 512
  temperature: 0.7
  
logging:
  level: "INFO"
  format: "%(asctime)s - %(name)s - %(levelname)s - %(message)s"
```

## 🧪 Verify Installation

Run the verification script:
```bash
python verify_installation.py
```

Expected output:
```
✓ Python version: 3.10.0
✓ All dependencies installed
✓ GPU support: Available (CUDA 11.8)
✓ Configuration loaded successfully
✓ Model loaded successfully

Installation verified! Ready to use Mindguard-AI.
```

## 🔥 GPU Support (Optional)

### For NVIDIA GPUs (CUDA)
```bash
# Install CUDA-enabled TensorFlow
pip install tensorflow-gpu

# Or for PyTorch
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### For Apple Silicon (M1/M2)
```bash
# TensorFlow for Apple Silicon
pip install tensorflow-metal

# PyTorch for Apple Silicon
pip install torch torchvision torchaudio
```

## 🐛 Troubleshooting

### Issue: Import Error
```bash
# Solution: Reinstall dependencies
pip install --upgrade --force-reinstall -r requirements.txt
```

### Issue: CUDA Not Found
```bash
# Check CUDA installation
nvidia-smi

# Reinstall CUDA-compatible version
pip install tensorflow-gpu==2.8.0
```

### Issue: Permission Denied
```bash
# On Linux/macOS, use sudo or adjust permissions
sudo pip install -r requirements.txt
# Or
pip install --user -r requirements.txt
```

## 🔄 Updating

### Update via pip
```bash
pip install --upgrade mindguard-ai
```

### Update from source
```bash
git pull origin main
pip install -r requirements.txt
```

## ❌ Uninstallation
```bash
# If installed via pip
pip uninstall mindguard-ai

# Remove virtual environment
deactivate
rm -rf venv

# Remove configuration files
rm -rf ~/.mindguard
```

## 📞 Getting Help

If you encounter issues:
1. Check the [FAQ](FAQ-and-Troubleshooting)
2. Search [existing issues](https://github.com/fabpot-glitch/Mindguard--AI-/issues)
3. Open a [new issue](https://github.com/fabpot-glitch/Mindguard--AI-/issues/new)

---

**Next Steps:** Check out the [API Documentation](API-Documentation) to start using Mindguard-AI!