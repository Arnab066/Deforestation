# AI-Based Deforestation Risk Assessment System

A remote sensing-based deforestation risk assessment application that combines optical image analysis, image intensity characteristics, and a Mamdani-style Fuzzy Inference System to identify and visualize potential deforestation zones.

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Backend-Flask-black.svg)](https://flask.palletsprojects.com/)
[![NumPy](https://img.shields.io/badge/Numerical_Computing-NumPy-013243.svg)](https://numpy.org/)
[![Scikit-Fuzzy](https://img.shields.io/badge/Fuzzy_Logic-Scikit--Fuzzy-green.svg)](https://pythonhosted.org/scikit-fuzzy/)
[![OpenCV](https://img.shields.io/badge/Image_Processing-Pillow-orange.svg)](https://python-pillow.org/)
[![Deployment](https://img.shields.io/badge/Deployment-Vercel-black.svg)](https://vercel.com/)

</div>

---

## Overview

The AI-Based Deforestation Risk Assessment System is a web-based application designed to analyze satellite imagery and visualize potential deforestation patterns through fuzzy-logic-based risk evaluation.

The application accepts optical RGB imagery and an optional second grayscale image for complementary intensity analysis. It processes the images, extracts vegetation-related and image-intensity characteristics, and evaluates them using a rule-based fuzzy inference engine.

The core assessment engine implements a Mamdani-style fuzzy rule evaluation approach using Scikit-Fuzzy and NumPy. The resulting pixel-level risk scores are classified into three categories: High, Medium, and Low.

The final assessment is presented through an interactive web dashboard with color-coded risk visualization.

## Problem Statement

Deforestation monitoring through satellite imagery involves identifying vegetation changes and interpreting potentially affected areas.

Some of the major challenges include:

- Identifying variations in vegetation characteristics from image data.
- Combining complementary image characteristics during risk assessment.
- Handling uncertainty in image-based classification.
- Making classification results easier to interpret.

This project explores a fuzzy-logic-based approach to address these challenges through predefined membership functions and inference rules.

## Key Features

- **Dual Image Input:** Accepts an optical RGB image and an optional second grayscale image.
- **Image Preprocessing:** Resizes input images to a standardized resolution of 224 × 224 pixels.
- **Vegetation Index Estimation:** Calculates a pseudo-NDVI-like metric using the green and red channels of the optical RGB image.
- **Image Intensity Normalization:** Normalizes grayscale image intensity into a range of 0 to 1.
- **Fuzzy Inference Engine:** Evaluates input characteristics using fuzzy membership functions and five predefined inference rules.
- **Pixel-Level Risk Assessment:** Calculates an individual risk score for every image pixel.
- **Risk Classification:** Categorizes results into High, Medium, and Low risk levels.
- **Risk Overlay Visualization:** Combines the original image with a color-coded risk map.
- **Interactive Dashboard:** Provides drag-and-drop image uploads and asynchronous result processing.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Numerical Computing | NumPy |
| Fuzzy Inference | Scikit-Fuzzy |
| Image Processing | Pillow |
| Visualization | Matplotlib |
| Scientific Computing | SciPy |
| Frontend | HTML5, CSS3, JavaScript |
| Communication | Fetch API |
| Deployment | Vercel |

## System Architecture

The application follows a modular architecture that separates image preprocessing, fuzzy inference, backend request handling, and frontend visualization.

### Processing Workflow

```text
                   USER
                     |
                     v
               WEB INTERFACE
                     |
                     v
                IMAGE UPLOAD
                     |
              +------+------+
              |             |
              v             v
          OPTICAL RGB    SECOND IMAGE
             INPUT        (OPTIONAL)
              |             |
              v             v
         RGB RESIZING   GRAYSCALE
              |         CONVERSION
              v             |
         PSEUDO-NDVI        v
         CALCULATION   NORMALIZATION
              |             |
              +------+------+
                     |
                     v
              FUZZY INFERENCE
                  ENGINE
                     |
                     v
              MEMBERSHIP
                EVALUATION
                     |
                     v
                FIVE FUZZY
                   RULES
                     |
                     v
               RISK SCORE
               CALCULATION
                     |
                     v
             PIXEL CLASSIFICATION
                     |
                     v
              RISK MAP OVERLAY
                     |
                     v
              OVERALL RISK
                EVALUATION
                     |
                     v
                JSON RESPONSE
                     |
                     v
               WEB DASHBOARD
```

### Processing Stages

**1. Image Input**

The user uploads an optical RGB image. A second image can optionally be uploaded for grayscale intensity analysis.

**2. Image Preprocessing**

The uploaded images are converted into the required formats and resized to 224 × 224 pixels.

**3. Feature Extraction**

The application calculates a pseudo-NDVI-like metric from the optical RGB image:

\[
PVI = \frac{G-R}{G+R+\epsilon}
\]

Where:

- \(G\) represents the green channel.
- \(R\) represents the red channel.
- \(\epsilon\) prevents division by zero.

The second grayscale image is normalized:

\[
S = \frac{I}{255}
\]

Where \(I\) represents the grayscale pixel intensity.

**4. Fuzzy Evaluation**

The extracted image features are passed to the fuzzy inference engine, where membership degrees are calculated and evaluated against five predefined rules.

**5. Risk Classification**

The resulting risk score matrix is converted into three categories using predefined thresholds.

**6. Visualization**

The risk classification map is blended with the original RGB image to generate a color-coded overlay.

**7. Result Delivery**

The Flask backend returns the overall risk classification and a Base64-encoded visualization through a JSON response.

## Fuzzy Inference Methodology

The core assessment engine is implemented in `utils/fuzzy_logic.py`.

It uses fuzzy membership functions to represent input characteristics and evaluates them through a predefined rule base.

### Input Variables

| Input Variable | Range | Membership Categories |
|---|---|---|
| Pseudo-NDVI | -1 to 1 | Low, Medium, High |
| Normalized Image Intensity | 0 to 1 | Low, Medium, High |

### Membership Functions

The implementation uses:

- Trapezoidal membership functions (`trapmf`).
- Triangular membership functions (`trimf`).

These functions assign membership degrees to the input values.

### Fuzzy Rule Base

The system implements five inference rules.

| Rule | Condition | Output |
|---|---|---|
| R1 | NDVI Low AND Intensity Low | High Risk |
| R2 | NDVI Low AND Intensity Medium | High Risk |
| R3 | NDVI Medium AND Intensity Low | Medium Risk |
| R4 | NDVI Medium AND Intensity Medium | Medium Risk |
| R5 | NDVI High OR Intensity High | Low Risk |

### Inference Operations

The fuzzy inference engine uses:

- Minimum operation for logical AND.
- Maximum operation for logical OR.
- Maximum aggregation to combine rule activations belonging to the same output category.

### Risk Score Calculation

The implementation calculates the final risk score using a weighted average of three fixed output centers.

| Risk Category | Output Center |
|---|---:|
| Low Risk | 20 |
| Medium Risk | 50 |
| High Risk | 80 |

The final score is calculated as:

\[
R = \frac{20A_L+50A_M+80A_H}
{A_L+A_M+A_H}
\]

Where:

- \(A_L\) represents low-risk activation.
- \(A_M\) represents medium-risk activation.
- \(A_H\) represents high-risk activation.

A small denominator safeguard is applied when all activations are zero.

This is a weighted-average output calculation rather than conventional centroid defuzzification.

## Risk Classification

Each pixel is classified according to its calculated fuzzy risk score.

| Risk Score | Classification | Visualization |
|---|---|---|
| 60 and above | High Risk | Red |
| 35 to below 60 | Medium Risk | Yellow |
| Below 35 | Low Risk | Green |

### Overall Risk Assessment

After generating the pixel-level risk score matrix, the application calculates its mean score:

\[
R_{\text{mean}} = \frac{1}{N}\sum_{i=1}^{N}R_i
\]

The overall image risk level is determined using the same classification thresholds.

## Project Structure

```text
Deforestation/
│
├── api/
│   └── index.py
│
├── utils/
│   ├── preprocess.py
│   ├── fuzzy_logic.py
│   └── dataset_generator.py
│
├── static/
│   ├── style.css
│   ├── script.js
│   └── output images
│
├── templates/
│   └── index.html
│
├── app.py
├── train.py
├── generate_dummy.py
├── requirements.txt
├── vercel.json
└── README.md
```

### Core Modules

| File | Responsibility |
|---|---|
| `app.py` | Flask application, routing, and prediction endpoint |
| `utils/preprocess.py` | Image loading, resizing, feature extraction, and visualization |
| `utils/fuzzy_logic.py` | Membership functions, fuzzy rules, and risk score calculation |
| `static/script.js` | Image uploads and asynchronous API requests |
| `static/style.css` | Frontend styling |
| `templates/index.html` | Main application interface |
| `api/index.py` | Serverless entry point for Vercel |
| `vercel.json` | Vercel routing configuration |
| `train.py` | Experimental CNN training pipeline |
| `utils/dataset_generator.py` | Experimental image patch generation and labeling |

## Installation and Setup

### Prerequisites

- Python 3.11 or later
- Git
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/Arnab066/Deforestation.git
cd Deforestation
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

### 5. Access the Application

Open the following address in your browser:

```text
http://localhost:5005
```

## API Documentation

The application exposes a Flask prediction endpoint for image processing and risk evaluation.

### Prediction Endpoint

| Property | Value |
|---|---|
| Endpoint | `/predict` |
| HTTP Method | POST |
| Content Type | multipart/form-data |
| Required Parameter | `image_s2` |
| Optional Parameter | `image_s1` |

### Request Parameters

| Parameter | Type | Description |
|---|---|---|
| `image_s2` | Image File | Required optical RGB image |
| `image_s1` | Image File | Optional second image for grayscale processing |

### Example Request

```bash
curl -X POST http://localhost:5005/predict \
  -F "image_s2=@sample_image.png" \
  -F "image_s1=@sample_sar.png"
```

### Example Response

```json
{
  "risk": "Medium",
  "output_image": "data:image/png;base64,..."
}
```

### Error Responses

| HTTP Status | Description |
|---|---|
| 400 | Required image missing or filename empty |
| 500 | Image processing or inference error |

## Application Screenshots

### Risk Assessment Output

![Fuzzy Risk Assessment](static/fuzzy_output_Screenshot%202026-04-05%20013840.png)

### Risk Map Visualization

![Risk Map](static/output_download.png)

The visualization combines the original image with a color-coded overlay representing the calculated risk classifications.

## Experimental CNN Training Pipeline

The repository also contains a separate experimental CNN training pipeline.

The `train.py` module defines a convolutional neural network with:

- Two convolutional layers.
- Max-pooling operations.
- A fully connected layer.
- A three-class softmax output.

The `utils/dataset_generator.py` module generates image patches and assigns low, medium, or high labels based on the mean vegetation-related index.

This training pipeline is separate from the active Flask prediction workflow, which currently uses the fuzzy inference engine.

## Limitations

- The current optical preprocessing uses standard RGB images rather than calibrated Sentinel-2 multispectral bands.
- The vegetation index is a pseudo-NDVI approximation using the green channel as an NIR proxy.
- The optional second image is processed as grayscale intensity; actual Sentinel-1 VV/VH polarization calibration and backscatter processing are not implemented.
- When the second image is omitted, the application derives grayscale input from the optical image.
- The application does not currently perform geospatial coordinate extraction or geographic mapping.
- Fuzzy membership functions and rules are predefined and require validation against reference datasets.
- Risk classifications should be treated as experimental image-based assessments rather than verified deforestation measurements.

## Future Improvements

- Integrate actual Sentinel-1 and Sentinel-2 satellite data products.
- Implement calibrated NDVI calculation using appropriate multispectral bands.
- Introduce SAR polarization and backscatter feature extraction.
- Implement georeferenced risk visualization.
- Incorporate temporal image comparisons for deforestation monitoring.
- Validate inference results against ground-truth datasets.
- Improve classification accuracy through systematic evaluation.
- Optimize image processing for larger satellite datasets.

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live-Demo-success?style=for-the-badge)](https://deforestation-eosin.vercel.app/)

</div>

## License

A license has not yet been specified. Refer to the repository's LICENSE file once one is added.

---

**AI-Based Deforestation Risk Assessment System**

A remote sensing and fuzzy-logic-based approach to experimental deforestation risk assessment.
