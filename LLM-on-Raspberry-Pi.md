## Details

This guide will help integrate llama.cpp (LLM inference engine) into your Buildroot-based embedded Linux system for Raspberry Pi.

---

## References

- **llama.cpp GitHub:** https://github.com/ggerganov/llama.cpp
- **Buildroot Package Example:** https://github.com/cu-ecen-aeld/buildroot-assignments-base
- **Model Downloads:** https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF

- **Working Project repo:** [Buildroot repo](https://github.com/cu-ecen-aeld/final-project-hawa7555), [Application repo](https://github.com/hawa7555/final-project-assignment-hawa7555)

---

## Requirements
1. Raspberry Pi 4 (4GB+ RAM recommended)

---

## Step 1: Validate on Raspbian OS First

**Always test on full Linux before Buildroot integration!**

```bash
# On Raspbian/Raspberry Pi OS
sudo apt update
sudo apt install -y build-essential git cmake

# Clone and build llama.cpp
cd ~
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
git checkout b4315
mkdir build && cd build
cmake .. -DGGML_CUDA=OFF
make -j4

# Binary location
~/llama.cpp/build/bin/llama-cli

# Create models directory
mkdir -p ~/models

# Download TinyLlama model
cd ~/models
wget https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF/resolve/main/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf

# Simple test
~/llama.cpp/build/bin/llama-cli \
  --model ~/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
  --prompt "Hello, how are you?" \
  -n 20
```
<img width="1343" height="485" alt="image" src="https://github.com/user-attachments/assets/20551130-1f78-4634-b2b7-0f81b779d1ba" />
<br><br>
<img width="1057" height="208" alt="image" src="https://github.com/user-attachments/assets/bcec282b-6841-4186-b563-e59a6e463f28" />

**If this doesn't work, fix it before proceeding to Buildroot!**

---

## Step 2: Create Buildroot Package

### 2.1 Create Directory Structure
- In your project repo, get buildroot as a submodule (as done in assignment 5 and further or you can clone/download buildroot also, but recommeneded is to do submodule)

```bash
cd ~/buildroot-assignments-base
mkdir -p base_external/package/llama-cpp
```

### 2.2 Create `Config.in`

Create file: `base_external/package/llama-cpp/Config.in`

```
config BR2_PACKAGE_LLAMA_CPP
	bool "llama-cpp"
	help
	  LLM inference
```

### 2.3 Create `llama-cpp.mk`

Create file: `base_external/package/llama-cpp/llama-cpp.mk`

```
LLAMA_CPP_VERSION = b4315
LLAMA_CPP_SITE = $(call github,ggerganov,llama.cpp,$(LLAMA_CPP_VERSION))
LLAMA_CPP_LICENSE = MIT
LLAMA_CPP_INSTALL_STAGING = NO
LLAMA_CPP_INSTALL_TARGET = YES

LLAMA_CPP_CONF_OPTS = \
	-DGGML_CUDA=OFF \
	-DGGML_METAL=OFF \
	-DLLAMA_CURL=OFF \
	-DBUILD_SHARED_LIBS=OFF

define LLAMA_CPP_INSTALL_TARGET_CMDS
	$(INSTALL) -D -m 0755 $(@D)/bin/llama-cli $(TARGET_DIR)/usr/bin/llama-cli
	$(INSTALL) -D -m 0755 $(@D)/bin/llama-server $(TARGET_DIR)/usr/bin/llama-server
endef

$(eval $(cmake-package))
```

### 2.4 Update Parent Config.in and external.desc

Edit `base_external/Config.in` and add:

```
source "$BR2_EXTERNAL_project_base_PATH/package/llama-cpp/Config.in"
```

Add `base_external/external.desc` and add:

```
name: PIASSISTANT
   desc: Pi AI voice tutor
```

---

## Step 3: Configure Buildroot

```bash
cd ~/buildroot
make menuconfig
```

Navigate through the menu:
```
Target packages  --->
    Pi AI voice tutor  --->
        [*] llama-cpp
```
<img width="1138" height="476" alt="menu_config_llama" src="https://github.com/user-attachments/assets/6ecf1048-c06a-4e6f-8bfc-96bfa88a65e7" />

---

## Step 4: Deploy Model File

**Include in Image**

```bash
# Create overlay directory
mkdir -p base_external/rootfs_overlay/root/models

# Download model (Tiny-1.1B is the smallest model)
wget -O base_external/rootfs_overlay/root/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
  https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF/resolve/main/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf

# In menuconfig, set:
# System configuration → Root filesystem overlay directories
# Value: $(BR2_EXTERNAL_project_base_PATH)/rootfs_overlay

# Rebuild
make
```

---

## Step 5: Build

```bash
cd ~/buildroot
make clean
make -j$(nproc)
```

**Build time:** 1-3 hours on first build.

---

## Step 6: Verify Build Output (on host)

```bash
# Check binary exists
ls -lh output/target/usr/bin/llama-cli

# Verify it's ARM64
file output/target/usr/bin/llama-cli
# Expected: ELF 64-bit LSB executable, ARM aarch64
```
<img width="1186" height="582" alt="image" src="https://github.com/user-attachments/assets/f5d6f286-897e-4126-9e2b-04792830cb4e" />

## Step 7: Flash SD Card
Flash sdcard.img from out output/images/

---

## Validation (on Pi)

### 1. Boot and Check Installation

Boot Raspberry Pi and login as root.

```bash
# Verify llama-cli is installed
which llama-cli
# Expected: /usr/bin/llama-cli

# Check help
llama-cli --help
```

![pi_llama_buildroot](https://github.com/user-attachments/assets/3d9c77df-10de-48e9-8dfa-bba205aaef00)

### 2. Test Basic Inference

```bash
# Run inference test
llama-cli \
    -m /root/models/tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf \
    -p "What is embedded Linux?" \
    -n 50
```

![pi_llama_prompt_buildroot](https://github.com/user-attachments/assets/508daf43-be1e-462e-bc54-2ce9dc62d156)

**Expected behavior:**
- Model loads (5-10 seconds)
- Text generation starts
- No crash/Segmentation faults

### 4. Verify Architecture

```bash
file /usr/bin/llama-cli
# Must show: ARM aarch64 (not x86-64!)
```

---

## Integration with Your Application

These examples can be used to integrate llama in your application code.

1. Loading llama in background script: https://github.com/hawa7555/final-project-assignment-hawa7555/blob/main/scripts/start_llama.sh

2. Response parser: https://github.com/hawa7555/final-project-assignment-hawa7555/blob/main/app/llm_interface.c

3. Testing LLM: https://github.com/hawa7555/final-project-assignment-hawa7555/blob/main/test/llm_test.c

4. Recipe for downloading model: https://github.com/cu-ecen-aeld/final-project-hawa7555/blob/main/base_external/package/ai-models/ai-models.mk


