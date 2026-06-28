# Gallery-models

Downloadable on-device model bundles for the **SmartGallery** app.

- MobileCLIP-S0 vision + text encoders (text-to-image search)
- OpenCV-Zoo YuNet (face detection) + SFace (face recognition), Apache-2.0

Files are attached to the `models-v1` release and fetched on first use by the app,
then verified by SHA-256 against `ModelCatalog.kt`. The application source lives in a
separate private repository.
