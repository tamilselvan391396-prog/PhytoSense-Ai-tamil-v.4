# PhytoSense – Tamil Traditional Plant Medicine AI

A GitHub Pages static website with Tamil/English UI, browser-side pretrained plant-disease image classification, local scan history, and farmer-configured watering check reminders.

## Publish on GitHub Pages (Android phone)
1. Download and extract `PhytoSense_Tamil_Traditional_AI.zip`.
2. Open GitHub in Chrome and sign in.
3. Create a **Public** repository named `PhytoSense-Tamil-Traditional-AI` (or another name).
4. Upload the *contents* of this folder to the repository root. `index.html` must be at the root, not inside another nested folder.
5. Open repository **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
7. Wait for deployment. Your URL will be `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## AI model
The app uses Transformers.js in the browser with the ONNX model:
`onnx-community/mobilenet_v2_1.0_224-plant-disease-identification-ONNX`

Model page: https://huggingface.co/onnx-community/mobilenet_v2_1.0_224-plant-disease-identification-ONNX

The model card describes 38 PlantVillage classes and reports 95.41% evaluation accuracy on its evaluation set. That is not a guarantee of field accuracy. PlantVillage images are often cleaner than real farm photos. This is a classifier, not a universal plant diagnostic system. It may not recognize all Tamil Nadu crops, nutrient deficiencies, pests, mixed infections, or abiotic stress.

**First use requires internet** to download Transformers.js and model files from jsDelivr / Hugging Face. Inference runs locally in the browser after loading; this project does not send leaf photos to its own server. Browser caching may help subsequent use, but fully offline model availability is not guaranteed.

## Traditional botanical guidance and safety
The built-in cards are deliberately conservative crop-care steps, not a validated prescription database. They do not claim that neem, nochi, pungam, tulsi or another home preparation cures a detected disease. A classifier label alone is not enough to prescribe an exact plant extract, concentration, dose, or spray interval safely. Get crop- and disease-specific confirmation from TNAU / a local agricultural extension officer. Do not spray untested mixtures near harvest, on edible produce, or around pollinators without qualified guidance. Test any locally approved product on a small area first and follow its label.

The app currently has specific explanatory cards for some common label groups (early blight, late blight, powdery mildew, bacterial spot and leaf mould); other classes show a safe referral message rather than inventing a remedy.

## Water reminders
This is a farmer-set **soil-check reminder**, not an automatic irrigation controller. The phone cannot know actual soil moisture or plant water need without a connected sensor. The reminder prompts the farmer to check soil and water only if needed. Browser notifications depend on permission, browser support and whether the site is allowed to run; they are not guaranteed alarm-clock reminders.

## Privacy and storage
- Image processing is performed in the browser.
- Scan history and reminder settings are saved in this browser's localStorage on this phone.
- Clearing browser/site data removes local history and settings.
- Do not use a shared phone if you want to keep scan history private.

## Main files
- `index.html` – user interface
- `style.css` – responsive mobile design
- `app.js` – AI model integration, bilingual content, history and reminders
- `sw.js` – cache of the website shell
- `manifest.webmanifest` – installable PWA metadata

## Credits and references
- ONNX Community model card: https://huggingface.co/onnx-community/mobilenet_v2_1.0_224-plant-disease-identification-ONNX
- Transformers.js: https://huggingface.co/docs/transformers.js
- PlantVillage dataset background: https://github.com/spMohanty/PlantVillage-Dataset

Check the model repository's current licence and terms before commercial distribution. This project is an educational farmer-support tool, not a replacement for local agricultural expertise.
