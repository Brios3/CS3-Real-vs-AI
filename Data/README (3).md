# B-Free AI-Generated Image Dataset

## Summary

This dataset comes from the B-Free project developed by Guillaro et al., which investigates methods for detecting AI-generated images. It was downloaded from the project's GitHub repository and contains real photographs and images labeled as fake, along with a CSV file of metadata such as image filenames, classification labels (REAL/FAKE), source identifiers, dates, dimensions, and URLs.

Minor data cleaning was performed. Solid-color images that had no corresponding identifiers in the CSV, and that appeared to have been included unintentionally, were removed because their origins were unclear and they were not represented in the dataset's metadata. A random selection of 290 real and 310 fake images was then drawn to create a dataset of 600 images, and the CSV was updated to include only the selected images.

The final dataset is stored in this folder as an image folder titled `BFree_images_600` and a metadata file named `BFree_images_600.csv`. It is the starting point for this case study.

## Provenance

The dataset was obtained from the [B-Free GitHub repository](https://github.com/grip-unina/B-Free), developed by Guillaro et al. as part of their research on AI-generated image detection. The images in this case study come from the B-Free collection of images that circulated online, described in the repository's [viral images dataset](https://github.com/grip-unina/B-Free/blob/main/viral_images_dataset/) section. The image files and the corresponding CSV, which contains classification labels, source identifiers, and other image metadata, were downloaded from the repository.

After reviewing the data, solid-color images that lacked CSV identifiers and appeared to have been included unintentionally were removed. A random selection of 290 real and 310 fake images was then drawn to create a dataset of 600 images, and the CSV was updated to retain only the selected records. The final metadata file contains only three variables: `filename`, `label`, and `source_id`. The original image content and associated metadata were otherwise preserved.

The original 1,100-image list is in `BFree_Original/BFree_viral_images.csv`. The scripts used for selection and cleaning are in the `scripts/` folder and document the procedure for reproducibility.

## License

The B-Free GitHub repository is publicly available through the Image Processing Research Group at the University of Naples Federico II (GRIP-UNINA). The repository uses a custom license that permits informational and nonprofit use of its software, provided that copyright notices are retained and the original authors are credited. Commercial use requires additional authorization.

This case study is intended for educational, noncommercial use. Please credit the original authors and repository if you use or share these data. See the license file in the B-Free repository for the full terms.

## Data Dictionary

The final dataset consists of 600 image records stored in a CSV file with three variables (`filename`, `label`, and `source_id`) and a corresponding folder containing the 600 image files (290 REAL and 310 FAKE).

| Variable | Data Type | Description | Considerations |
|---|---|---|---|
| `filename` | String | Unique identifier specifying the filename and location of the image within the dataset. | Can be used to organize the images for model training and to remove unwanted images during preprocessing. |
| `label` | String | Classifies the image as real (`REAL`) or AI-generated (`FAKE`). | Target variable for binary image classification. Can be encoded as REAL = 1 and FAKE = 0. |
| `source_id` | String | Unique identifier associated with the image's original source. | Can be used to identify related images or images from the same source. Make sure related images are not included in both training and testing sets, which would cause data leakage. |

## Reference

Guillaro, F., Zingarini, G., Usman, B., Sud, A., Cozzolino, D., & Verdoliva, L. (2025). A bias-free training paradigm for more general AI-generated image detection. *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*, 18685-18694. https://doi.org/10.1109/CVPR52734.2025.01741
