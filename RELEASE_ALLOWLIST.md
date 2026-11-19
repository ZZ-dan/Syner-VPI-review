# Private review package boundary

Included: Electron application files, third-party notices, app.asar, backend source, dependency files, historical model weights, empty feature template, feature dictionary, aggregate-parameter synthetic example, model-provenance notes and smoke-test report.

Excluded: resources/validation, patient runtime trees, real CT/DICOM/NIfTI, segmentation masks, study_state, case-level K40 input/results and real-case screenshots. Patient-demo buttons and HTTP routes are disabled. Default application and patient-data directories use separate review names.

The application requires an external 64-bit Python 3.12 imaging environment. The CT legacy and K40 archived models are distinct from the final manuscript model; see README_REVIEW_DRAFT.md. This is a private research demonstration build, not an independently validated clinical deployment.

Do not add local patient data or runtime folders to the repository or Release. Keep large application archives in the private Release rather than Git history. No public software license or DOI has been assigned by this preparation.
