# palmpay-ml

Palm recognition model for the PalmPay payment demo.

- Model: ResNet18 (ImageNet pretrained) with a 128-number output, trained with CosFace loss
- Data: Tongji Contactless Palmprint Dataset (ROI images, 600 palms, two sessions). The data is not included here.
- Test: open-set. Test palms were not used in training. Enroll with session 1, test with session 2 (about 61 days later).
- Result: EER 6.00%; FAR 1% gives FRR 16.08%; FAR 0.1% gives FRR 34.67%
- Notebook: practice/PalmPay_Palm_Vein_Model.ipynb (outputs included)
- Website using the model: https://github.com/altasin30-bot/palmpay

Dataset: please download it from its official page and follow its terms of use. Cite the Tongji dataset paper.
## Dataset

Tongji Contactless Palmprint Dataset (ROI images, 600 palms, two sessions).
Official page: https://cslinzhang.github.io/ContactlessPalm

The images are not included in this repository. Please download them from the official page and follow its terms of use (research use).

## Citation

L. Zhang, L. Li, A. Yang, Y. Shen, and M. Yang, "Towards contactless palmprint recognition: A novel device, a new benchmark, and a comprehensive evaluation," Pattern Recognition, vol. 69, pp. 199-212, 2017. DOI: 10.1016/j.patcog.2017.04.016

![ROC curve and score distribution](roc_and_scores.png)
## Results

| Metric | Value |
|---|---|
| EER | 6.00% (threshold 0.273) |
| FAR 1% | FRR 16.08% (threshold 0.396) |
| FAR 0.1% | FRR 34.67% (threshold 0.526) |

Test: 120 palms not used in training. Enroll with the average of 10 session 1 images, test with session 2 images (about 61 days later): 1,200 genuine and 142,800 impostor tries.
## How to run

1. Download the Tongji ROI images from the official page and put them in Google Drive (folders `session1` and `session2`).
2. Open notebooks/PalmPay_Palm_Vein_Model.ipynb in Google Colab with a GPU.
3. Set `DATA_DIR` in Step 1 and run the cells from top to bottom.
4. The last cell saves `palm_embed.onnx` and `palm_model_config.json`.
## Files

| File | What it is |
|---|---|
| notebooks/PalmPay_Palm_Vein_Model.ipynb | Main training notebook (outputs included) |
| notebooks/step01_cosine_similarity.ipynb | Early step: cosine similarity |
| notebooks/step03_image_to_vector.ipynb | Early step: baseline image to 128 numbers |
| notebooks/step04_embed_endpoint.ipynb | Early step: Flask endpoint for image upload |
