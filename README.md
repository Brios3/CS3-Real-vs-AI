# DS 4002 / CS3: Can You Trust an AI Image Detector?

A case study for second-year UVA students on what model results actually tell us.

Your campus news team wants to know whether an image detector could help flag questionable pictures before publication. You have 600 labeled images and the results from an existing ResNet50 detector. Your job is to decide how far those results can be trusted.

## Getting Started

1. Consult the Hook Document (`Hook_Document.pdf`).
2. Consult the Rubric (`Rubric.pdf`) to understand the case study goals and submission requirements.
3. Review the readings in the `supplemental_materials/` folder. Each file has a short summary and a link to the full text. Consider reading them in this order: "The Harmful Effects of Artificial Intelligence" -> "Binary Image Classification Using ResNet50" -> "Transfer Learning and Fine-Tuning" -> "Classification: Accuracy, Recall, Precision, and Related Metrics" -> "What Is Data Leakage in Machine Learning?" -> the B-Free paper.
4. After completing the readings, review the format of the data.
5. Once you are familiar with the structure of the data, consult the `scripts/` folder to begin.

## FAQs

**Where do I find the data?**
Everything you need is in the `data/` folder. The 600 images are in `data/BFree_images_600/` and their labels and sources are in `data/BFree_images_600.csv`. The subset contains 290 real and 310 AI-generated images.

**What is a high-level overview of what I am doing?**
You will examine an image classifier and the evidence behind it. The detector is built on the pretrained ResNet50 model, which uses transfer learning so you do not have to build a neural network from scratch. You will look at how the images were selected and split, how the results were produced, and what the numbers do and do not show. Then you will write a short recommendation for the editor. The Rubric has the full details.

**Do I have to retrain the model?**
No. The existing results are in the `output/` folder. The modeling script is in `scripts/` if you want to run it yourself.

**Will I get the same results if I rerun the model?**
Not necessarily. Neural network training involves randomness, so results can differ between runs. Part of your job is deciding what that means for how much to trust a single reported number.

**Where can I source the original data?**
The images come from the B-Free dataset, which contains authentic and AI-generated images that have circulated online.
- Original image list (CSV of labels and sources for 1,100 images): [BFree_viral_images.csv](https://1drv.ms/x/c/0d5d38a0ff3deff8/IQAY_fKMFnDsR4bT0m1UWcaGAUuraGveRiW6AO9caVCCQuY?e=eXV2JL). A copy is also in `data/BFree_Original/`.
- B-Free viral images dataset (where the images come from): https://github.com/grip-unina/B-Free/blob/main/viral_images_dataset/
- Instructions for downloading the original images: https://github.com/grip-unina/B-Free/blob/main/README.md (also summarized in `data/BFree_Original/DataRetrieval.md`).

You do not need to download the original dataset. The 600-image subset is already preprocessed and stored in the `data/` folder. If you want more of a challenge, you are welcome to start from the original list, but this is not required.

**What do the data look like?**
`BFree_images_600.csv` lists each image, its label (real or AI-generated), and its source. The images have been cleaned, resized to 224 x 224 pixels, and checked for unreadable files. See `data/Data_Appendix.md` for column descriptions.

**How is the project structured?**

```
Main Directory
README.md                       # Case study overview and documentation
Hook_Document.pdf               # Case study motivation and introduction
Rubric.pdf                      # Grading criteria and project guidelines
REFERENCES.md                   # Key readings to get you started
data/
    Data_Appendix.md            # Dataset details
    BFree_images_600.csv        # Labels and sources for the 600 images
    BFree_images_600/           # The 600 selected images (290 real, 310 AI-generated)
    BFree_Original/
        BFree_viral_images.csv  # Labels and sources for the original 1,100 images
        DataRetrieval.md        # How to obtain the original dataset
scripts/
    01_ImageDownload.py         # Download images from the B-Free list
    02_RemoveImages.py          # Remove unavailable or unreadable images
    03_Cleaning.py              # Clean the downloaded data
    04_Selecting600.py          # Select the 600-image subset
    05_Resizing.py              # Resize images to 224 x 224
    06_UpdateCSV.py             # Update the CSV to match the final images
    resnet_model.py             # ResNet50 modeling and evaluation
supplemental_materials/         # Reading summaries with links to the full text
    The_Harmful_Effects_of_AI.md
    Binary_Image_Classification_ResNet50.md
    Transfer_Learning_TensorFlow.md
    Classification_Metrics_Google.md
    What_is_Data_Leakage_IBM.md
    B-Free_Bias-Free_Training_Paradigm.md
output/
    README.md                   # Describes each output file
    (training and validation graphs, metrics, confusion matrix)
```

**What software and libraries will I need?**
This case study was built with Python 3.13 in Visual Studio Code on Windows 11 and macOS. Consider installing:

| Package | Version | Purpose |
|---|---|---|
| tensorflow | 2.21.0 | build and run the ResNet50 model |
| keras | 3.15.1 | high-level interface for building the model |
| numpy | 2.4.6 | math operations, store data as arrays |
| pandas | 3.0.3 | clean, process and explore the data |
| matplotlib | 3.11.2 | create plots |
| Pillow | 13.0.0 | open and resize images |
| scikit-learn | 1.9.1 | compute precision, recall, F1-score and confusion matrices |
| seaborn | 0.13.2 | create plots |

## Readings

All readings are in `supplemental_materials/` as short summaries with links to the full text.

| Reading | Why read it |
|---|---|
| The Harmful Effects of Artificial Intelligence | Why detecting AI-generated images matters |
| Binary Image Classification Using ResNet50 | How a ResNet50 classifier is set up (explainer) |
| Transfer Learning and Fine-Tuning | What "pretrained model" really means |
| Classification: Accuracy, Recall, Precision, and Related Metrics | How to read the detector's scores |
| What Is Data Leakage in Machine Learning? | Why a good score can be misleading |
| A Bias-Free Training Paradigm for More General AI-Generated Image Detection | Why detectors struggle outside the lab (technical article) |

See `REFERENCES.md` for full citations.

## Reproducing the Analysis (Optional)

1. Clone or download this repository and open the project folder in Visual Studio Code.
2. Confirm that `BFree_images_600.csv` and the `BFree_images_600` image folder are in the `data/` folder.
3. Install the required Python packages.
4. Run `scripts/resnet_model.py`.
5. Check that results are saved in the `output/` folder.

You do not need to run the `01` to `06` scripts. They document how the 600-image subset was created.

*For second-year UVA students. Educational evaluation, not a deployment claim.*
