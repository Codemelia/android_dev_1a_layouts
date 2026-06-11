# android_dev_1a_layouts
Exploring Linear and Constraint Layouts on Android Studio

## Project Summary
This project, **1a_layouts**, focuses on the core fundamentals of Android UI development, specifically transitioning between different layout managers and managing the project's build configuration.

### Key Activities:
*   **Layout Exploration**: Set up a project to compare **LinearLayout** and **ConstraintLayout**.
*   **Resource Customization**: Modified app resources, including vector drawables and global styles in `themes.xml`.
*   **Dependency Management**: Updated the project to use modern **Version Catalogs** (`libs.versions.toml`) and resolved "Unresolved reference" errors for `androidx.appcompat`.
*   **Build Verification**: Used Gradle to ensure project stability after configuration changes.

## Learning Points

### 1. Layout Managers
*   **LinearLayout**: 
    *   **Simplicity**: Best for simple, single-row or single-column arrangements.
    *   **Weights (`layout_weight`)**: Distributes space proportionally among children.
*   **ConstraintLayout**:
    *   **Flat Hierarchy**: Keeps the UI "flat" for better rendering performance, avoiding nested layouts.
    *   **Relative Positioning**: Every view needs at least one horizontal and one vertical constraint to be positioned correctly.

### 2. Android Development Essentials
*   **AppCompat**: Using `AppCompatActivity` ensures backward compatibility for modern UI features on older Android versions.
*   **Gradle & Version Catalogs**: Centralizing dependencies in `libs.versions.toml` makes project maintenance easier.
*   **Themes and Styles**: Using `themes.xml` for consistent global styling across the app.

### 3. Troubleshooting Workflow
*   **Resolving Dependencies**: Followed the process of identifying missing libraries, updating the version catalog, implementing the dependency in `build.gradle.kts`, and performing a Gradle sync.
