# Summary

- Dataset: UDTIRI-Crack
- Task: segmentation
- Images: 2500
- Annotations: 6598
- Classes: 1 (crack)

## Notes

- 2,138 of the 2,500 images are crops of images in other LRDDB packages: Crack500 (657, downscaled regions), CrackLS315 (187), CrackSC (277), CrackTree260 (308), CRKWH100 (132), and 577 of the DeepCrack537 images, cut from DeepCrack photos that CrackSeg9k holds whole. LRDDB image totals count them in those packages, so this package adds 362 unique images. The other 115 DeepCrack537 images were not found among CrackSeg9k's DeepCrack photos, and the ShadowCrack images (247) could not be checked against a source; both are counted here.
- Only the training (1,500) and validation (400) images have labels. The 600 test images come without masks, so the testing split is marked unannotated.
- Countries are assigned by source dataset from the file-name prefixes 1_ to 7_ (the seven sources in alphabetical order). United States, 934 images: Crack500 (657) and CrackSC (277). China, 1,566 images: CrackLS315 (187), CrackTree260 (308), CRKWH100 (132), ShadowCrack (247) and DeepCrack537 (692; curated at Wuhan University, though it includes third-party and web-sourced images).
- The release also has two image-only sets, UDTIRI-Crack Generalization1 (200 images, 320x320 patches from CrackNJ156) and Generalization2 (100 images, from AigleRN). They have no labels and are not part of the package.
- File names restart in each split: 600 names occur in more than one split for different images, so identify an image by its split and file name.
