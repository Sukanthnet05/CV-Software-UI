# VisionPro CV Suite

**Enterprise AI Computer Vision Platform**

VisionPro CV Suite is a modular computer vision application intended for industrial monitoring, automated inspection, object detection, tracking, counting, and analytics. The goal is to bring camera management, AI model workflows, and operational monitoring into one desktop application.

> **Project status:** Planning and UI design. The architecture and feature list below describe the intended system; they should not be interpreted as already implemented.

## Table of Contents

- [Project Goals](#project-goals)
- [Planned Features](#planned-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Data Storage](#data-storage)
- [Typical Workflow](#typical-workflow)
- [Development Roadmap](#development-roadmap)
- [Proposed Repository Structure](#proposed-repository-structure)
- [Build and Run](#build-and-run)
- [Configuration and Security](#configuration-and-security)
- [Contributing](#contributing)
- [License](#license)

## Project Goals

- Provide one desktop interface for multiple computer vision workflows.
- Connect and manage local cameras and RTSP video streams.
- Run AI inference locally, with optional hybrid deployment in the future.
- Support custom datasets, annotation, model training, and model deployment.
- Store structured events and metadata for reporting and analysis.
- Keep video recordings, image snapshots, and model files in filesystem storage rather than placing large binary files in the database.

## Planned Features

| Module | Purpose |
|---|---|
| Home | System overview, camera status, and activity summary |
| Cameras | Add, configure, enable, disable, and monitor camera streams |
| Datasets | Import and organize image and video datasets |
| Annotate | Create and edit image annotations and labels |
| Train | Configure and run model-training workflows |
| Models | Manage model versions and metadata |
| Deploy | Assign models and inference settings to cameras |
| Monitor | View live camera feeds and inference results |
| Detection | Detect objects across configured classes |
| Classification | Classify images or detected objects |
| Segmentation | Generate pixel-level object masks |
| Tracking | Maintain object identities across video frames |
| Counting | Count products, packages, vehicles, or other objects |
| Analytics | Explore event history, charts, and reports |
| Alerts | Configure rules and notifications |
| Plugins | Extend the platform with additional capabilities |
| Settings | Configure application, storage, and system preferences |
| License Management | Manage product licensing when commercial licensing is implemented |

### Initial industrial use cases

1. **Production inspection:** identify defective products, missing components, and packaging errors.
2. **Product counting:** count bottles, packets, boxes, or other products on conveyor belts.
3. **Truck loading verification:** count packages loaded into vehicles and retain event records.
4. **Vehicle and people monitoring:** detect, classify, and track objects in configured areas.
5. **Workplace safety:** identify configured safety-rule violations, such as missing protective equipment.

## Technology Stack

The following is the proposed stack. Exact versions and dependencies should be pinned as implementation begins.

| Layer | Proposed technology |
|---|---|
| Operating system | Windows 11 (initial target) |
| Desktop UI | Qt 6, Qt Quick, QML |
| Application core | C++17 or C++20 |
| Build system | CMake |
| Compiler | MSVC |
| Video and image processing | OpenCV |
| Video decoding / streaming | FFmpeg and RTSP-compatible components |
| AI inference | ONNX Runtime |
| Initial model family | YOLO-compatible models |
| Database | PostgreSQL |
| Testing | CTest and a suitable C++ unit-test framework |
| Version control | Git |

Python may be used for model experimentation, dataset preparation, and training tools. The desktop application's camera management, core infrastructure, and production inference integration should remain in the C++ application where practical.

## Architecture

```text
+------------------------------------------------------+
|                  Qt 6 / QML Frontend                 |
| Dashboard | Cameras | Datasets | Annotate | Monitor   |
| Train | Deploy | Counting | Analytics | Settings     |
+---------------------------+--------------------------+
                            |
                     Qt / C++ interface
                            |
+---------------------------v--------------------------+
|                    C++ Application Core              |
| Camera Manager | Stream Manager | Model Manager       |
| Event Manager  | Configuration  | Logging             |
+---------------------------+--------------------------+
                            |
              +-------------+-------------+
              |                           |
+-------------v-------------+ +-----------v------------+
|       Video Pipeline      | |       AI Pipeline       |
| OpenCV                    | | ONNX Runtime            |
| FFmpeg / RTSP             | | Detection / Classification|
| Frame preprocessing       | | Segmentation / Tracking |
+-------------+-------------+ +-----------+------------+
              |                           |
              +-------------+-------------+
                            |
+---------------------------v--------------------------+
|                    Data Management                   |
| PostgreSQL: metadata, events, configuration, history |
| Filesystem: recordings, snapshots, datasets, models  |
+------------------------------------------------------+
```

### Processing flow

1. A camera source provides a video stream.
2. The camera and stream managers connect to and decode the stream.
3. Frames are passed through preprocessing.
4. The inference engine runs the selected model.
5. Optional tracking and counting logic processes detections over time.
6. Events and metadata are written to PostgreSQL.
7. Snapshots and recordings are saved to configured filesystem locations.
8. The Qt interface displays live results and historical analytics.

### Design principles

- Keep UI code separate from application and processing logic.
- Use bounded queues and explicit backpressure between video-processing stages.
- Avoid blocking the UI thread with camera I/O or inference.
- Make camera, model, and storage components independently testable.
- Treat camera failures and database disconnections as recoverable conditions.
- Make GPU acceleration optional and provide a CPU fallback where supported.

## Data Storage

Use PostgreSQL for structured, searchable data and the filesystem for large media assets.

| Data | Recommended storage |
|---|---|
| Camera configurations | PostgreSQL |
| Model metadata and versions | PostgreSQL |
| Detection and tracking events | PostgreSQL |
| User and role metadata | PostgreSQL |
| Application configuration | PostgreSQL and/or local config files |
| Training datasets | Filesystem |
| Trained model files | Filesystem |
| Video recordings | Filesystem |
| Image snapshots | Filesystem |
| Application logs | Rotating log files; selected events may also be stored in PostgreSQL |

Store paths, timestamps, identifiers, and metadata in database records. Do not store every video frame or full-length recording as a PostgreSQL BLOB by default.

## Typical Workflow

1. Create a camera entry and configure its source.
2. Test the stream and verify connection status.
3. Select an available model or import a supported model.
4. Configure inference settings and detection classes.
5. Assign the model to one or more cameras.
6. Start monitoring and review detections.
7. Configure counting lines, regions, or alert rules where supported.
8. Review event history and export reports.

## Development Roadmap

The roadmap is indicative. Features should be marked complete only after implementation and testing.

- [ ] **Phase 1 — Application foundation**
  - [ ] Create the Qt 6 / QML application shell.
  - [ ] Establish CMake build configuration.
  - [ ] Define C++ module boundaries and interfaces.
  - [ ] Add configuration and logging.
  - [ ] Add automated build and test checks.

- [ ] **Phase 2 — Camera engine**
  - [ ] Implement local webcam input.
  - [ ] Implement RTSP input.
  - [ ] Add camera configuration and status management.
  - [ ] Add reconnect handling and stream diagnostics.
  - [ ] Add multi-camera scheduling and resource limits.

- [ ] **Phase 3 — AI inference**
  - [ ] Integrate ONNX Runtime.
  - [ ] Load and validate supported models.
  - [ ] Implement preprocessing and postprocessing.
  - [ ] Add GPU execution-provider support where available.
  - [ ] Add CPU fallback and inference benchmarks.

- [ ] **Phase 4 — Vision functionality**
  - [ ] Object detection.
  - [ ] Classification.
  - [ ] Segmentation.
  - [ ] Object tracking.
  - [ ] Line, region, and object counting.

- [ ] **Phase 5 — Data and events**
  - [ ] Design the PostgreSQL schema and migrations.
  - [ ] Persist camera and model configuration.
  - [ ] Persist detection and counting events.
  - [ ] Implement snapshot and recording storage.
  - [ ] Add retention and cleanup policies.

- [ ] **Phase 6 — Operations and analytics**
  - [ ] Add alert rules and notification integrations.
  - [ ] Add dashboards and historical analytics.
  - [ ] Add report generation and export.
  - [ ] Add plugin interfaces.
  - [ ] Add user roles and permissions if required.

- [ ] **Phase 7 — Packaging**
  - [ ] Create a Windows installer.
  - [ ] Bundle or document required runtime dependencies.
  - [ ] Add deployment and backup documentation.
  - [ ] Implement licensing if the product is commercialized.

## Proposed Repository Structure

This is a starting point; adjust it as the implementation evolves.

```text
VisionPro-CV-Suite/
├── CMakeLists.txt
├── README.md
├── LICENSE
├── .gitignore
├── cmake/
├── config/
│   ├── app.example.toml
│   └── cameras.example.toml
├── docs/
│   ├── architecture.md
│   ├── database-schema.md
│   └── development-setup.md
├── resources/
│   ├── icons/
│   ├── images/
│   └── qml/
├── src/
│   ├── app/
│   ├── core/
│   ├── cameras/
│   ├── video/
│   ├── inference/
│   ├── tracking/
│   ├── counting/
│   ├── storage/
│   ├── events/
│   ├── analytics/
│   └── plugins/
├── ui/
│   ├── Main.qml
│   ├── components/
│   └── pages/
├── models/
│   └── README.md
├── scripts/
├── tests/
└── third_party/
```

Do not commit private camera URLs, credentials, large datasets, recordings, generated build directories, or private model files to the repository.

## Build and Run

A complete build cannot be provided until the repository contains its CMake targets and the required dependencies. The intended workflow is:

1. Install Qt 6 with the Qt Quick/QML modules required by the application.
2. Install a compatible Visual Studio C++ toolchain.
3. Install CMake and Git.
4. Install or configure OpenCV, FFmpeg, ONNX Runtime, and PostgreSQL client libraries.
5. Configure dependency paths using CMake presets or documented CMake options.
6. Configure and build the project.
7. Run the application and verify the required runtime DLLs are available.

Example commands once the project has a working `CMakeLists.txt`:

```powershell
cmake -S . -B build -DCMAKE_PREFIX_PATH="C:/Qt/6.x/msvc2022_64"
cmake --build build --config Release
```

Replace the Qt path and version with the installation actually present on the development machine. These commands are a template, not a claim that the current project already builds.

## Configuration and Security

- Keep secrets and real camera credentials out of source control.
- Provide example configuration files with placeholder values.
- Restrict access to camera streams and recorded footage.
- Use least-privilege database accounts.
- Validate file paths and imported model files.
- Define retention policies for recordings, snapshots, and event history.
- Log operational errors without logging passwords, tokens, or other secrets.
- Obtain appropriate authorization before connecting to or monitoring cameras.

## Contributing

Contributions should follow the project's module boundaries and include tests for new behavior where practical.

1. Create a feature branch.
2. Make a focused change.
3. Build the affected targets.
4. Run relevant tests.
5. Update documentation.
6. Submit a pull request describing the change and how it was tested.

## License

No license has been selected yet. Until a license is added, all rights remain with the copyright holder and reuse or redistribution is not automatically permitted. Add an appropriate `LICENSE` file before publishing or accepting external contributions.
