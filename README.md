# Project: AI Noise Cancellation

This project is a simple, buildable example demonstrating an AI Noise Cancellation application. It's designed to be used as a template for new ESP-IDF projects. The core logic for the application resides in the `main` component, which includes a collection of pre-trained models. The project relies on several key ESP-IDF components to function correctly.

***

## Project Folder Contents

The project **AINC_coreUtil** is built using the CMake build system. It contains a single source file, `app_main.cpp`, written in C and C++, located in the `main` folder. The project's build configuration is defined by `CMakeLists.txt` files that provide directives for the build system.

Below is a short explanation of the files and folders:

``` bash
├── CMakeLists.txt
├── main
│   ├── CMakeLists.txt
│   ├── idf_component.yml
│   ├── app_main.cpp
│   └── models
│       └── (multiple .espdl, .info, .json, and .onnx files)
└── README.md
```

* **`CMakeLists.txt` (top level)**: The main configuration file for the entire project.
* **`main/CMakeLists.txt`**: Configuration for the `main` component, which includes the primary source code.
* **`main/idf_component.yml`**: Defines the project's dependencies on other components.
* **`main/app_main.cpp`**: The main application file, where the `app_main()` function is located.
* **`main/models/`**: This folder contains multiple pre-trained models in various formats (`.espdl`, `.onnx`, etc.) used by the AI Noise Cancellation application.

***

## Dependencies

This project uses the **ESP-IDF component manager** to handle its dependencies, which are defined in `idf_component.yml`. The following components are required for the project to build successfully:

* `espressif__esp_new_jpeg`
* `espressif__esp-dl`
* `espressif__esp-dsp`

These components will be automatically downloaded and managed by the build system.

***

## How to Use This Project

To seamlessly use this project, clone the Git repository and then set up the build environment. This process ensures all dependencies are correctly handled and the project builds without issues.

1. **If project already set up navigate to folder containing sdkconfig**

   The files you see when cloning the repo should be:
   * sdkconfig
   * partitions.csv
   * build/
   * main/

2. **Clone the repository:**

    ``` bash
    git clone https://github.com/Voex-Tech/ai-noise-cancellation-2025.git
    ```

3. **Set the ESP-IDF target:**
    Configure your ESP-IDF environment to target your specific chip,`esp32s3`.

    ```bash
    idf.py set-target esp32s3
    ```

    Or bottom left of VS code toolbar if **ESP-IDF extention** is installed

4. **Build and flash:**
    Build the project, which will automatically download the necessary dependencies, and then flash it to your ESP device.

    ```bash
    idf.py build flash
    ```

     Or bottom left of VS code toolbar if **ESP-IDF extention** is installed.
