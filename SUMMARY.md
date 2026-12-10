# Summary

- Dataset: UDTIRI-Crack
- Task: segmentation
- Images: 2500
- Annotations: 6598
- Classes: 1 (crack)

## Notes

- Five of the seven source datasets (Crack500, CrackLS315, CrackSC, CrackTree260 and CRKWH100) have their own LRDDB packages, so LRDDB image totals count the overlapping images twice.
- Only the training (1,500) and validation (400) images have labels. The 600 test images come without masks, so the testing split is marked unannotated.
- Countries are assigned by source dataset from the file-name prefixes 1_ to 7_ (the seven sources in alphabetical order). United States, 934 images: Crack500 (657) and CrackSC (277). China, 1,566 images: CrackLS315 (187), CrackTree260 (308), CRKWH100 (132), ShadowCrack (247) and DeepCrack537 (692; curated at Wuhan University, though it includes third-party and web-sourced images).
- The release also has two image-only sets, UDTIRI-Crack Generalization1 (200 images, 320x320 patches from CrackNJ156) and Generalization2 (100 images, from AigleRN). They have no labels and are not part of the package.
