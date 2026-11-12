# State of system

**Status: fully working.**

- The app is deployed and live at https://vision-saas.wl.r.appspot.com
- The upload form works, including image preview.
- The server receives the image, calls Google Cloud Vision label detection, and returns a formatted list of labels with confidence scores.
- Invalid input (non-image file, file over 10 MB, no file) shows an error page.

**Known limitations (not bugs)**
- Label detection returns general labels for the whole image (e.g. "Mountain", "Water"). It does not read text or identify specific objects. For a screenshot of a web page it returns labels like "Web page" and "Screenshot".
- Maximum upload size is 10 MB.
- Vision API usage depends on billing being enabled on the Google Cloud project.

**Known issues:** none.
