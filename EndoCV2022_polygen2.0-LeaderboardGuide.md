### Submitting your inference masks at different test rounds

**Segmentation leaderboard:**
- Please follow below folder structure:
*make sure each of the folder contains the exact number of files as in provided for the inference and located in right folder*

> TeamName/segmentation/round1/#yourMasks (all masks should be in .tif format)--> make sure you can visualise using ImageJ - Corrupted masks will throw exceptions and not provide you metrics)

> TeamName/segmentation/round2/#yourMasks (all masks should be in .tif format --> make sure you can visualise using ImageJ - Corrupted masks will throw exceptions and not provide you metrics)

- Zip your folder and [Upload your **segmentation** submission](https://endocv2022.grand-challenge.org/evaluation/segmentation-task-for-round-i-polypgen20/submissions/create/)

- Note: all files in segmentation should be ``fileName.tif``

**Detection leaderboard:**

- Folder structure and files that need to be inside your submission:

- To convert all your predictions from VOC to json (single file), [please see here](https://github.com/sharibox/EndoCV2021-polyp_det_seg_gen/blob/main/voc2jsonCOCO.py)

- [Other conversions like yolo2voc can be found here](https://github.com/sharibox/EAD2019)

> TeamName/detection/round1.json

> TeamName/detection/round2.json

- Zip your folder and [upload your **detection** submission](https://endocv2022.grand-challenge.org/evaluation/round-i-det-gen/submissions/create/)

``Wait for the result to appear. Due to large amount of data, this might take a while (approximately 5-10 mins..., please do not send us any email before this!!!) ``
