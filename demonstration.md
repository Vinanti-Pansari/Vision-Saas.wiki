# demonstration

Live app: https://vision-saas.wl.r.appspot.com

## 1. Before: upload form

The client HTML form, before any image is chosen.

![Upload form](images/01-form-empty.png)

## 2. Before: image selected

An image (`mountain.jpeg`) is chosen. A preview is shown, with buttons to pick a different image or run detection.

![Image selected](images/02-form-image-selected.png)

## 3. After: detected labels

The server sent the image to Google Cloud Vision and returned an HTML page with the uploaded image and the detected labels.

![Results page](images/03-results-top.png)

## 4. After: full label list

Labels are listed with a confidence bar and percentage, two per row.

![Label list](images/04-results-labels.png)

**Result for `mountain.jpeg`:** Blue (98.8%), Mountainous landforms (98.1%), Water (98.1%), Mountain (97.7%), Nature (97.5%), Natural landscape (94.7%), Wilderness (94.5%), Glacial landform (93.7%), Mountain range (93.4%), Highland (91.6%).
