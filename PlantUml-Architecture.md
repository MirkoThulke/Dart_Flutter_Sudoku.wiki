# Sudoku Flutter App – Architecture & Diagrams

[Download PDF](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/all_diagrams.pdf)

## 1. Application Overview

![app.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/app.png)
![main](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/main.png)
![home_page.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/home_page.png)
![help_page.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/help_page.png)

---

## 2. Application Architecture

![lib.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/lib.png)
![data_provider.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/data_provider.png)
![process_data](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/process_data.png)
![store_data](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/store_data.png)
![export](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/export.png)

---

## 3. UI Layout

![app_bar_actions.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/app_bar_actions.png)
![top_action_buttons.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/top_action_buttons.png)
![toggle_buttons_section](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/toggle_buttons_section.png)
![toggle_buttons](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/tree/master/doc/diagrams/toggle_buttons.png)
![pattern_buttons.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/pattern_buttons.png)
![number_buttons.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/number_buttons.png)
![set_reset_buttons.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/set_reset_buttons.png)
![undo_icon_buttons.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/undo_icon_buttons.png)
![add_remove_toggle](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/add_remove_toggle.png)

![secure_button](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/secure_button.png)
![user_feedback.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/user_feedback.png)
![size_config.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/size_config.png)


---

## 4. Sudoku Domain Model

![sudoku_grid.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/sudoku_grid.png)
![sudoku_block.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/sudoku_block.png)
![sudoku_element.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/sudoku_element.png)



---

## 6. Rust Integration

![ffi.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/ffi.png)
![shared_types.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/shared_types.png)

### Rust Matrix

![rust_matrix.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/rust_matrix.png)


---

## 7. Logging

![sudoku_logging.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/sudoku_logging.png)

---

## 8. Development Setup

![launch.json.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/launch.json.png)
![tasks.json.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/tasks.json.png)
![setup_adb_wsl.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/setup_adb_wsl.png)

### Build Scripts

![build_flutter.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/build_flutter.png)
![build_rust.sh.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/build_rust.sh.png)
![build_all.sh.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/build_all.sh.png)

![clean_flutter.sh.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/clean_flutter.sh.png)
![clean_gradle_cache.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/clean_gradle_cache.png)

---

## 9. CI/CD & Deployment

![reproducibility_model.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/reproducibility_model.png)
![Deployment_Sequence.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/Deployment_Sequence.png)

### Jenkins

![jenkinsfile.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/jenkinsfile.png)
![dockerfile_jenkins.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/dockerfile_jenkins.png)
![compose_jenkins.yaml.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/compose_jenkins.yaml.png)
![jenkins_setup_host_dirs.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/jenkins_setup_host_dirs.png)

---

## 10. Container & Security

![Dockerfile.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/Dockerfile.png)
![workspace_cache_security.png](https://github.com/MirkoThulke/Dart_Flutter_Sudoku/blob/main/doc/diagrams/workspace_cache_security.png)

---
