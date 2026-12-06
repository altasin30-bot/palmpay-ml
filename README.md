# palmpay-ml

Palm recognition model for the PalmPay payment demo.

- Model: ResNet18 (ImageNet pretrained) with a 128-number output, trained with CosFace loss
- Data: Tongji Contactless Palmprint Dataset (ROI images, 600 palms, two sessions). The data is not included here.
- Test: open-set. Test palms were not used in training. Enroll with session 1, test with session 2 (about 61 days later).
- Result: EER 6.00%; FAR 1% gives FRR 16.08%; FAR 0.1% gives FRR 34.67%
- Notebook: practice/PalmPay_Palm_Vein_Model.ipynb (outputs included)
- Website using the model: https://github.com/altasin30-bot/palmpay

Dataset: please download it from its official page and follow its terms of use. Cite the Tongji dataset paper.
