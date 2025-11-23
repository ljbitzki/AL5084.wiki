# Sprint 2

## Goal 1.1: 06/10/2025
### Progress in implementing basic functionalities.
> Initial implementation of basic functionalities.

- Creation of the initial code structure in the [repository](https://github.com/ljbitzki/AL5084);

- Creation of the [CLI](https://github.com/ljbitzki/AL5084/blob/main/al5084.py) for the execution of the functionalities;

- Initial development of the [capture](https://github.com/ljbitzki/AL5084/blob/main/cap.py) module;

- Initial development of the [features](https://github.com/ljbitzki/AL5084/blob/main/feat.py) extraction module.

## Goal 1.2: 06/10/2025
### Identification of areas for optimization.
> Identification of areas for optimization.

- [CLI](https://github.com/ljbitzki/AL5084/blob/main/al5084.py) for the execution of functionalities:

- Improve parameter handling to better guide the intended execution.

- [Capture](https://github.com/ljbitzki/AL5084/blob/main/cap.py) module:

- Implement a mechanism to limit the maximum file size.

- Implement a continuous capture mechanism with rotation, either by time or by maximum size.

- Study the possibility of each tool always performing a complete file finalization so that the last entry is not considered truncated and invalid.

- [features](https://github.com/ljbitzki/AL5084/blob/main/feat.py) module:

CICFlowMeter fails when the capture is incomplete (with interruption); it is necessary to try to work around these cases.

- Study the possibility of parallel execution (perhaps using Celery?).

- Study and improve the extracted features (all tools).

- Evaluation will be in parallel with the development of the dataset generation and consolidation module.

- Develop dataset generation and consolidation module.

- Develop analysis and prediction module with Machine Learning.

## Goal 1.3: 06/10/2025
### Start of documentation.

> Start of documentation.

- Initial documentation of the development environment, technical requirements for reproduction, and implemented functionalities.

- Use of the [wiki](https://github.com/ljbitzki/AL5084/wiki) for recording the progress of (activities x classes) and documentation, and the [README.md](https://github.com/ljbitzki/AL5084/blob/main/README.md) for technical documentation.

- Use of the [panel](https://github.com/users/ljbitzki/projects/1) of the project itself on Github for task management.

***

## Goal 2.1: 10/13/2025
### Continued implementation of additional features.
> Significant progress with additional features (working).
- Adaptation of the CLI with [Rich/Textualize](https://github.com/Textualize/rich) for memoria and usability testing. See [al5084_rich.py](https://github.com/ljbitzki/AL5084/blob/main/al5084_rich.py) in the repository.
- Adaptation of the CLI with [Streamlit](https://streamlit.io/) for memoria and usability testing. See [al5084_streamlit.py](https://github.com/ljbitzki/AL5084/blob/main/al5084_streamlit.py) in the repository.
- Opted to continue development using **Streamlit**.

- Improvements to previous processes ([Capture](https://github.com/ljbitzki/AL5084/blob/main/cap.py) and [Features/Flows](https://github.com/ljbitzki/AL5084/blob/main/feat.py))
- Deployment of [Celery](https://docs.celeryq.dev/) to transform actions into decoupled tasks.

- Creation of a simple viewer for generated files.

- Start of development of the dataset generation module [ds.py](https://github.com/ljbitzki/AL5084/blob/main/ds.py) and incorporation into the Streamlit interface.

## Goal 2.2: 10/13/2025
### Application of identified optimizations.

> Optimizations applied with evident positive impact.

- With the creation of the tool's user interface using Streamlit, functionalities are accessible through formatted forms, ensuring (or at least attempting to ensure) the correct formatting of parameters.

- The implementation of Celery enabled the execution of different functionalities without the need to wait for the completion of the previous task.

- It will possibly now be possible to create mechanisms for continuous and unattended pipeline execution.

- The start of development of the dataset generation module and its incorporation into the Streamlit interface helps to compose the pipeline for the tool's objective.

- The initial version of the feature/flow file viewer facilitates the monitoring of generated files.

- CICFlowMeter still presents execution difficulties depending on the type of capture file.

- Evaluate the incorporation of NTLFlowLyzer (a fork of CICFlowMeter).

## Goal 2.3: 10/13/2025
### Continuation of documentation.

> Evolution in documentation.

- Continuity and improvements in the development environment documentation, technical requirements for reproduction, and implemented functionalities.

- Use of the [wiki](https://github.com/ljbitzki/AL5084/wiki) for recording the progress of (activities x classes) and documentation, and the [README.md](https://github.com/ljbitzki/AL5084/blob/main/README.md) for technical documentation.

- Use of the [panel](https://github.com/users/ljbitzki/projects/1) of the project itself on Github for task control.

***

## Goal 3.1: 10/20/2025 - 11/03/2025
### Completion of the implementation of additional functionalities.

> Functionalities implemented and working as expected.

- Inclusion of [NTLFlowLyzer](https://github.com/ahlashkari/NTLFlowLyzer) in the feature extraction module.

## Goal 3.2: 10/20/2025 - 11/03/2025
### Finalization of optimizations.
> Optimizations applied with significant and measurable positive impact.

- Adaptation of the CLI for full support of task queuing with Celery.

- Correction of the .pcap format in the capture module.

- Inclusion of NTLFlowLyzer in the feature extraction module pipeline.

- Internationalization of the code.

## Goal 3.3: 10/20/2025 - 11/03/2025
### Completion of documentation.
> Complete, clear, and detailed documentation.

- Inclusion of Streamlit in the documentation.

- Inclusion of the NTLFlowLyzer installation steps.

- Creation of a continuous and automated data collection and extraction process.