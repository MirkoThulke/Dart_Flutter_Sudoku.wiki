## PlantUML architecture overview

# Sudoku Flutter App – Architecture & Diagrams

[Download PDF](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/all_diagrams.pdf)

## 1. Application Overview

![app](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/app.png)
![main](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/main.png)
![home_page](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/home_page.png)
![help_page](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/help_page.png)

---

## 2. Application Architecture

![lib](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/lib.png)
![MyApp_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/MyApp_ClassDiagram.png)
![MyHomePage_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/MyHomePage_ClassDiagram.png)
![App_Bootstrap_Provider_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/App_Bootstrap_Provider_ClassDiagram.png)

![data_provider](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/data_provider.png)
![process_data](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/process_data.png)
![store_data](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/store_data.png)
![export](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/export.png)

---

## 3. UI Layout

![app_bar_actions](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/app_bar_actions.png)
![top_action_buttons](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/top_action_buttons.png)
![toggle_buttons_section](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/toggle_buttons_section.png)
![toggle_buttons](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/toggle_buttons.png)

![add_remove_toggle](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/add_remove_toggle.png)
![secure_button](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/secure_button.png)
![user_feedback](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/user_feedback.png)
![size_config](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/size_config.png)

---

## 4. Sudoku Domain Model

![sudoku_grid](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/sudoku_grid.png)
![sudoku_block](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/sudoku_block.png)
![sudoku_element](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/sudoku_element.png)

### Class Diagrams

![SudokuGrid_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/SudokuGrid_ClassDiagram.png)
![SudokuBlock_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/SudokuBlock_ClassDiagram.png)
![SudokuElement_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/SudokuElement_ClassDiagram.png)

---

## 5. Button Components

![PatternButtons_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/PatternButtons_ClassDiagram.png)
![NumberButtons_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/NumberButtons_ClassDiagram.png)
![SetResetButtons_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/SetResetButtons_ClassDiagram.png)
![UndoIconButtons_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/UndoIconButtons_ClassDiagram.png)

![TopActionButtons_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/TopActionButtons_ClassDiagram.png)
![AddRemoveToggle_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/AddRemoveToggle_ClassDiagram.png)
![ToggleButtonsSample_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/ToggleButtonsSample_ClassDiagram.png)
![SecureButton_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/SecureButton_ClassDiagram.png)
![CustomAppBar_ClassDiagram](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/CustomAppBar_ClassDiagram.png)

---

## 6. Rust Integration

![ffi](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/ffi.png)
![shared_types](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/shared_types.png)

### Rust Matrix

![rust_matrix](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/rust_matrix.png)
![rust_matrix_001](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/rust_matrix_001.png)
![rust_matrix_002](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/rust_matrix_002.png)

---

## 7. Logging

![sudoku_logging](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/sudoku_logging.png)

---

## 8. Development Setup

![launch.json](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/launch.json.png)
![tasks.json](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/tasks.json.png)
![setup_adb_wsl](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/setup_adb_wsl.png)

### Build Scripts

![build_flutter](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/build_flutter.png)
![build_rust.sh](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/build_rust.sh.png)
![build_all.sh](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/build_all.sh.png)

![clean_flutter.sh](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/clean_flutter.sh.png)
![clean_gradle_cache](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/clean_gradle_cache.png)

---

## 9. CI/CD & Deployment

![Reproducibility_Model](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Reproducibility_Model.png)
![Deployment_Sequence](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Deployment_Sequence.png)

### Jenkins

![Jenkins_Pipeline_With_Architecture](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Jenkins_Pipeline_With_Architecture.png)
![Jenkins_Sudoku_Dockerfile](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Jenkins_Sudoku_Dockerfile.png)
![Jenkins_Docker_Compose_Deployment](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Jenkins_Docker_Compose_Deployment.png)
![jenkins_setup_host_dirs](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/jenkins_setup_host_dirs.png)

---

## 10. Container & Security

![Dockerfile](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Dockerfile.png)
![Workspace_vs_Cache_Security](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/Workspace_vs_Cache_Security.png)

---
