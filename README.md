# Scientific Figure-Caption Evaluation

A zero-shot evaluation of a pretrained Vision-Language Model (SigLIP) for matching scientific figures with their corresponding captions.

## Project Overview

This project evaluates how accurately a pretrained image-text model understands and matches scientific figures with their original captions.

The project uses the **SigLIP (Google)** model to generate image and text embeddings and measure their similarity. It also analyzes the 10 worst image-caption matches and uses **BLIP** to generate captions for newly uploaded images.

## Objectives

- Load 1,000 scientific image-caption pairs.
- Display and inspect sample scientific figures.
- Clean short captions and duplicate images.
- Generate image and text embeddings using pretrained SigLIP.
- Evaluate image-to-text and text-to-image retrieval.
- Calculate Recall@1, Recall@5, and Recall@10.
- Analyze the 10 worst matching examples.
- Generate captions for new images using BLIP.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Hugging Face Datasets | Dataset loading |
| PyTorch | Deep learning framework |
| Transformers | Pretrained models |
| SigLIP | Image-text matching |
| BLIP | Image caption generation |
| NumPy & Pandas | Data processing |
| Matplotlib | Visualization |
| ReportLab | Report generation |

## Dataset

**Dataset:** [SciCap-MLBCAP](https://huggingface.co/datasets/TEAMREBOOTT-AI/SciCap-MLBCAP)

- Source: Hugging Face
- Initial samples: 1,000
- Cleaning: Short captions and duplicate images removed.
- Final cleaned samples: 1,000

## Methodology

1. **Dataset Loading:** Load 1,000 scientific figure-caption pairs.
2. **Data Cleaning:** Remove short captions and duplicate images.
3. **Embedding Generation:** Use pretrained SigLIP to convert images and captions into numerical representations.
4. **Similarity Calculation:** Calculate cosine similarity between image and text embeddings.
5. **Evaluation:** Measure retrieval performance using Recall@1, Recall@5, and Recall@10.
6. **Failure Analysis:** Identify and examine the 10 worst image-caption matches.
7. **Image Captioning:** Use pretrained BLIP to generate captions for newly uploaded images.

## Evaluation Metrics

- **Recall@1:** Correct caption appears at the first position.
- **Recall@5:** Correct caption appears within the top 5 results.
- **Recall@10:** Correct caption appears within the top 10 results.

Both image-to-text and text-to-image retrieval are evaluated.

## Project Structure

```text
scientific-figure-caption-evaluation/
│
├── scientific_figure_caption_evaluation.ipynb
├── README.md
├── recall_metrics.png
├── SigLIP_Failure_Report.pdf
├── scicap_1000_cleaned.csv
│
└── sample_images/
```

## How to Run

1. Open the notebook using Google Colab.
2. Install the required Python libraries.
3. Load the SciCap dataset.
4. Run the data cleaning and preprocessing steps.
5. Generate embeddings using SigLIP.
6. Run the evaluation and failure analysis.
7. Upload a new image to generate a caption using BLIP.

## Pretrained Models

- [Google SigLIP Base](https://huggingface.co/google/siglip-base-patch16-224)
- [Salesforce BLIP Base](https://huggingface.co/Salesforce/blip-image-captioning-base)

## Key Features

- Zero-shot image-text matching.
- Scientific figure-caption retrieval.
- Retrieval accuracy evaluation.
- Failure case analysis.
- AI-based image caption generation.

## Note

This project uses pretrained models without training or fine-tuning them. SigLIP is used for image-text retrieval, while BLIP is used separately for generating captions.

## Author

**Ajay K**


GitHub: [Add your GitHub profile link](https://github.com/)

---

*This project was developed as part of a technical evaluation of pretrained Vision-Language Models on scientific figure-caption matching.*
