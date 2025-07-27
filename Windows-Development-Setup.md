# 🧰 Windows Development Setup

## 📥 Clone the Project Repository

Before setting up your environment, clone the project repository from GitHub:

```bash
git clone https://github.com/belobradi/ObavestiMe.git
cd ObavestiMe
```

> Replace the URL with the actual project repository link.

---

## 💻 Setup with Visual Studio 2022

### ✅ Prerequisites

* Install **[Visual Studio 2022](https://visualstudio.microsoft.com/)**

  * During installation, select the **Desktop development with C++** workload.

### ⚙️ Environment Setup

1. Open **Command Prompt (CMD)**.

2. Run the Visual Studio environment script:

   ```cmd
   "C:\Program Files\Microsoft Visual Studio\2022\<Edition>\VC\Auxiliary\Build\vcvars64.bat"
   ```

   Replace `<Edition>` with your installed edition (e.g., `Community`, `Professional`).

3. Initialize the project from ObavestiMe root:

   ```cmd
   setup.bat
   ```

---

## 🧪 Setup with Visual Studio Code

### ✅ Prerequisites

* Install **[Visual Studio Code](https://code.visualstudio.com/)**

* Install the **C/C++ Extension Pack** via the Extensions Marketplace:

  * Includes:

    * C/C++ by Microsoft
    * C/C++ Themes
    * CMake Tools

* Download and install **[CMake](https://cmake.org/download/)**
  Make note of the `bin` directory path.

### ⚙️ Environment Setup

1. Open **Command Prompt (CMD)**.

2. Set the CMake path:

   ```cmd
   set "CMAKE_PATH=C:\Path\To\CMake\bin"
   set "PATH=%CMAKE_PATH%;%PATH%"
   ```

3. Initialize the project from ObavestiMe root:

   ```cmd
   setup.bat
   ```
