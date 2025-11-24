# Sprint 3

## Goal 1: 11/17/2025
### Progress in the implementation of the Machine Learning module.
- Initial implementation of the Machine Learning module.
  - Initially implemented the unsupervised module [IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) from the Python module `sklearn.ensemble.IsolationForest`.

### Removal of the CICFlowMeter package from the feature extraction module.
- The module presents instabilities and processing problems with certain types of captures and it is not possible to adapt it to the pipeline.
  - The module has been "abandoned" for four years, without updates or bug fixes (as previously reported).

### Execution Chaining:
- Implementation of module chaining via `continuous` and `pipeline` arguments in the [main CLI](https://github.com/ljbitzki/AL5084/blob/main/al5084.py).
- Using the `continuous` argument, where one of the parameters is time in seconds, a capture is initiated and ends when that value of seconds expires. Immediately upon completion of the capture, another is initiated and, in parallel, the previously saved file begins to be processed by the feature extraction, consolidation into a single dataset, and unsupervised ML training modules. The process remains continuously in this loop until interrupted by the operator.
  - `Capture for x seconds` 🠒 `Feature Extraction` 🠒 `Dataset Consolidation` 🠒 `Unsupervised Training` 🠒 `Capture` 🠒 `...`
- Using the `pipeline` argument, the input parameter is a previously captured file, and all other processing in the remaining modules occurs automatically until ML training.
  - `Capture File` 🠒 `Feature Extraction` 🠒 `Dataset Consolidation` 🠒 `Unsupervised Training`

## Goal 2: 11/24/2025
### System Documentation
- Completion of code internationalization, README.md and Wiki.
- Several improvements to the documentation
- Added `Docstrings` to all module functions
- Added comments to all logical elements

### Improvements to the consolidated dataset generation process
- Summarization of features and identification/removal of rows without relevant data

### Improvements to the unsupervised ML module
- Output ordered by largest difference and score
  - Labeling prototype (aiming at future supervised ML module)