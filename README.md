<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Liveness Detection Server SDK for Linux and Docker

This repository demonstrates the KBY-AI face liveness detection (face anti-spoofing) server SDK for Linux, delivered as a Dockerized Flask API. You can test liveness detection with both image files and base64-encoded images.

The SDK can be customized to meet your specific requirements.

## Quick Start

Pull and run the prebuilt Docker image:

```bash
sudo docker pull kbyai/face-liveness-detection:latest
sudo docker run -e LICENSE="xxxxx" -p 8080:8080 -p 9000:9000 kbyai/face-liveness-detection:latest
```

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/face-liveness-detection)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Server) Features

  | Face Liveness Detection (this repository)      | Face Recognition |
  |------------------|------------------|
  | <b>Face Detection</b>        | Face Detection    |
  | <b>Face Liveness Detection</b>        | Face Recognition (Face Matching)    |
  | <b>Pose Estimation</b>        | Pose Estimation    |
  | <b>68-Point Face Landmark Detection</b>        | 68-Point Face Landmark Detection    |
  | <b>Face Quality Calculation</b>        | Face Quality Calculation        |
  | <b>Face Occlusion Detection</b>        | Face Occlusion Detection        |
  | <b>Eye Closure Detection</b>        | Eye Closure Detection       |
  | <b>Mouth Opening Check</b>        | Mouth Opening Check        |

### Face SDK (Server) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | ➡️        | <b>[Face Liveness Detection - Linux](https://github.com/kby-ai/FaceLivenessDetection-Docker)</b>    | <b>Face Liveness Detection</b> |
  | 2        | [Face Liveness Detection - Windows](https://github.com/kby-ai/FaceLivenessDetection-Windows)    | Face Liveness Detection |
  | 3        | [Face Liveness Detection - C#](https://github.com/kby-ai/FaceLivenessDetection-CSharp-.Net)    | Face Liveness Detection |
  | 4        | [Face Recognition - Linux](https://github.com/kby-ai/FaceRecognition-Docker)    | Face Recognition |
  | 5        | [Face Recognition - Windows](https://github.com/kby-ai/FaceRecognition-Windows)    | Face Recognition |
  | 6        | [Face Recognition - C#](https://github.com/kby-ai/FaceRecognition-CSharp-.NET)    | Face Recognition |

> Looking for the mobile version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Try the API

### Online Demo

Test the SDK with your own images in the [KBY-AI online demo](https://web.kby-ai.com).

  ![Face liveness detection server example](https://github.com/kby-ai/FaceLivenessDetection-Docker/assets/125717930/4fd2c1ca-3552-4c6e-b8c2-4a12d7c92ca6)

### Postman

  You can test the API with Postman using these endpoints:
  - Image file: send a `POST` request to `http://18.221.33.238:8080/check_liveness`.
  - Base64-encoded image: send a `POST` request to `http://18.221.33.238:8080/check_liveness_base64`.

    Download the [Postman collection](https://github.com/kby-ai/FaceLivenessDetection-Docker/blob/main/postman/kby-ai-live.postman_collection.json) to get started quickly.

    ![Face liveness detection server example](https://github.com/kby-ai/FaceLivenessDetection-Docker/assets/125717930/b24b1145-08af-46ca-8ffa-65aa020749b4)

## SDK License

This SDK requires a license for each machine it runs on.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/FaceLivenessDetection-Docker/blob/6aafd08dba5093600008ec66df39f362e53f9bb8/app.py#L36-L48

To request a license, send us the machine code returned by the `getMachineCode` function:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## How to Run

### 1. System Requirements

  - CPU: 2 cores or more (Recommended: 8 cores)
  - RAM: 4 GB or more (Recommended: 8 GB)
  - HDD: 4 GB or more (Recommended: 8 GB)
  - OS: Ubuntu 20.04 or later
  - Dependencies: OpenVINO™ Runtime 2022.3

### 2. Setup and Test

  - Clone the repository:
    ```bash
    git clone https://github.com/kby-ai/FaceLivenessDetection-Docker.git
    ```
  - Download the [model files from Google Drive](https://drive.google.com/file/d/1bYl0p5uHXuTQoETdbRwYLpd3huOqA3wY/view?usp=share_link).
    ```bash
    cd FaceLivenessDetection-Docker
    
    wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1bYl0p5uHXuTQoETdbRwYLpd3huOqA3wY' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=1bYl0p5uHXuTQoETdbRwYLpd3huOqA3wY" -O data.zip && rm -rf /tmp/cookies.txt
    
    unzip data.zip
    ```
  - Build the Docker image:
    ```bash
    sudo docker build --pull --rm -f Dockerfile -t kby-ai-live:latest .
    ```
  - Run the Docker container:
    ```bash
    sudo docker run -v ./license.txt:/home/openvino/kby-ai-live/license.txt -p 8080:8080 kby-ai-live
    ```
  - Send us the machine code to receive your license key.

    Then replace the contents of `license.txt` with the license key you received, and run the Docker container again.

    ![Face liveness detection server example](https://github.com/kby-ai/FaceLivenessDetection-Docker/assets/125717930/216f1306-a758-4e47-a8fe-159f3c84f53b)

    ![Face liveness detection server example](https://github.com/kby-ai/FaceLivenessDetection-Docker/assets/125717930/2eff3496-abc2-4e70-bee1-4195375f42e6)

  - Test the API with Postman using these endpoints:

    Image file: send a `POST` request to `http://{xx.xx.xx.xx}:8080/check_liveness`.

    Base64-encoded image: send a `POST` request to `http://{xx.xx.xx.xx}:8080/check_liveness_base64`.

    Download the [Postman collection](https://github.com/kby-ai/FaceLivenessDetection-Docker/blob/main/postman/kby-ai-live.postman_collection.json) to get started quickly.   

### 3. Run the Gradio Demo

  - Install Gradio
    Make sure the required dependencies are installed.

    Gradio requires Python 3.6 or later.

    Install Gradio with pip:
    ```bash
    pip install gradio
    ```
  - Run the demo:
    ```bash
    cd gradio
    python demo.py
    ```
  - Open the demo at `http://127.0.0.1:9000`.

## About SDK

### 1. Initializing the SDK

**Step 1**

  Get the machine code and use it to request a license.
  ```python
  machineCode = getMachineCode()
  print("machineCode: ", machineCode.decode('utf-8'))
  ```

**Step 2**

  Activate the SDK with the license you received.
  ```python
  setActivation(license.encode('utf-8'))
  ```  
  Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 3**

  After activation, initialize the SDK.
  ```python
  initSDK("data".encode('utf-8'))
  ```
  The parameter is the path to the model.

  Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 2. Enumerations and Structures

  - SDK_ERROR

    Return values of the `initSDK` and `setActivation` functions.

    | Feature| Value | Name |
    |------------------|------------------|------------------|
    | Successful activation or initialization        | 0    | SDK_SUCCESS |
    | License key error        | -1    | SDK_LICENSE_KEY_ERROR |
    | App ID error (not used in the server SDK)       | -2    | SDK_LICENSE_APPID_ERROR |
    | License expiration        | -3    | SDK_LICENSE_EXPIRED |
    | Not activated      | -4    | SDK_NO_ACTIVATED |
    | Failed to initialize SDK       | -5    | SDK_INIT_ERROR |

- FaceBox

    The output of the face detection function.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Face rectangle        | int    | x1, y1, x2, y2 |
    | Liveness score (0 ~ 1)        | float    | liveness |
    | Face angles (-45 ~ 45)        | float    | yaw, roll, pitch |
    | Face quality (0 ~ 1)        | float    | face_quality |
    | Face luminance (0 ~ 255)       | float    | face_luminance |
    | Eye distance (pixels)       | float    | eye_dist |
    | Eye closure (0 ~ 1)       | float    | left_eye_closed, right_eye_closed |
    | Face occlusion (0 ~ 1)       | float    | face_occlusion |
    | Mouth opening (0 ~ 1)       | float    | mouth_opened |
    | 68-point facial landmarks        | float[]    | landmarks_68 |

    > 68-point facial landmarks

    <img alt="68-point facial landmark diagram" src="https://user-images.githubusercontent.com/125717930/235560305-ee1b6a39-5dab-4832-a214-732c379cabfd.png" width=500/>

### 3. APIs

  - Face Detection

    A single function detects faces and returns face liveness, face orientation (yaw, roll, pitch), face quality, facial occlusion, eye closure, mouth opening, and facial landmarks.

    Example:

    ```python
    faceBoxes = (FaceBox * maxFaceCount)()
    faceCount = faceDetection(image_np, image_np.shape[1], image_np.shape[0], faceBoxes, maxFaceCount)
    ```

    Parameters:

    * Byte array of the RGB image buffer.
    * Width of the image.
    * Height of the image.
    * The `FaceBox` array allocated with `maxFaceCount` for storing the detected faces.
    * Maximum number of `FaceBox` objects.

    It returns the number of detected faces.

### 4. Thresholds

  Default thresholds:

  https://github.com/kby-ai/FaceLivenessDetection-Docker/blob/1e89ec05f49d55807164a92d19abc5149054ce2a/app.py#L17-L29
