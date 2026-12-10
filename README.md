# Backup Lab
### Interactive Backup & Disaster Recovery Simulator

<p align="center">
  **An Interactive Educational Website for Understanding Data Backup, Data Protection, and Disaster Recovery.**
</p>

---

## 1. Project Overview

**Backup Lab** is an interactive educational web application designed to explain the concept of data backup and demonstrate its importance in protecting information against data loss.

The project combines theoretical knowledge with a practical simulation environment, allowing users to understand how backup systems work through direct interaction.

Instead of presenting backup concepts through static text alone, the website provides an interactive experience where users can select real files from their computers, create backup packages, simulate data-loss incidents, and restore their files.

The project was developed as an academic demonstration for the Software Engineering program at Başakşehir University.

## 2. Project Objectives

The main objectives of Backup Lab are:

- Explain the concept of Backup and its importance in modern computing.
- Demonstrate how data backup and recovery processes work.
- Introduce the 3-2-1 backup strategy.
- Help users understand the risks of data loss.
- Demonstrate the differences between backup, synchronization, replication, and archiving.
- Provide a practical environment for creating and restoring backup files.
- Demonstrate how backup strategies help protect information during unexpected incidents.
- Connect theoretical concepts with practical application through an interactive interface.

## 3. Website Features

### 3.1 Educational Content

The website provides organized educational material covering:

- Definition and origin of the term Backup.
- The purpose and importance of data backup.
- How backup systems work.
- Real-world backup applications.
- Benefits for businesses, developers, and individual users.
- The 3-2-1 backup strategy.
- Backup alternatives and related technologies.
- Free and paid backup solutions.
- Advantages, limitations, and practical considerations.
- References and learning resources.

### 3.2 Interactive 3D Environment

The website includes a three-dimensional visual environment that represents backup infrastructure and storage components.

The interactive scene helps users understand the relationship between:

- Original data.
- Backup storage.
- Cloud storage.
- Remote storage.
- Data recovery.

Visual changes help demonstrate what happens to different storage destinations during simulated disaster scenarios.

### 3.3 Practical Backup Laboratory

The practical laboratory is the core interactive feature of the project.

It allows users to work with real files through the browser and experience a simplified backup and recovery workflow.

**Main capabilities:**

- Select real files from the local computer.
- Choose simulated backup destinations.
- Generate a downloadable backup package.
- Simulate different data-loss scenarios.
- Import a previously created backup package.
- Restore files from an available backup.
- Download recovered files.

## 4. How the Practical Application Works

The practical laboratory demonstrates the basic backup and recovery lifecycle through the following steps.

### Step 1: Select Files

The user selects one or more files from their computer using the browser's file selection interface.

Supported examples include:

- PDF documents.
- Word documents.
- Images.
- Text files.
- Other browser-readable files.

The selected files are processed locally within the browser.

### Step 2: Select Backup Destinations

The user can select different simulated storage destinations:

- External Drive.
- Cloud Storage.
- Remote Server.

These destinations represent different storage locations in a backup infrastructure.

Selecting destinations updates the laboratory simulation. It does not establish actual connections to cloud providers or remote servers.

### Step 3: Create a Backup

When the user clicks **Start Backup**, the application:

1. Reads the selected files.
2. Processes their contents.
3. Encodes file contents using Base64.
4. Organizes the file information into a JSON structure.
5. Generates a downloadable backup package.
6. Saves the package through the browser's download mechanism.

The resulting JSON file contains information such as file names, MIME types, and encoded file contents.

The downloaded package can be kept for future recovery operations.

### Step 4: Simulate Disaster Scenarios

The laboratory provides three educational scenarios:

**Fire Scenario**

Simulates damage to the computer and the selected on-site external storage destination.

**Ransomware Scenario**

Simulates a ransomware incident affecting the original computer and connected on-site storage.

**Accidental Deletion Scenario**

Simulates the loss of original files due to accidental deletion.

The three-dimensional environment and status indicators visualize the simulated impact of each incident.

These scenarios are educational simulations. They do not execute real ransomware, damage hardware, or delete files from the user's computer.

### Step 5: Restore Files

After a disaster scenario, the user can initiate the recovery process.

The application:

1. Reads the available backup package.
2. Extracts the stored file information.
3. Reconstructs the file contents.
4. Generates downloadable copies of the recovered files.

The restored files can then be opened and checked by the user.

### Step 6: Import an Existing Backup

Users can also import a previously downloaded JSON backup package.

This makes it possible to demonstrate recovery even after refreshing or reopening the website.

The user selects the backup package through the import option and then starts the restoration process.

## 5. The 3-2-1 Backup Strategy

Backup Lab introduces the widely recognized 3-2-1 backup strategy.

The strategy consists of three principles:

| Principle | Explanation |
|---|---|
| 3 Copies | Keep three copies of important data, including the original. |
| 2 Media Types | Store copies using at least two different storage media or types. |
| 1 Off-site Copy | Keep at least one backup copy in a separate physical location. |

This approach helps reduce the risk of losing all available copies of important information during a single incident.

The practical laboratory uses simulated destinations to explain this strategy.

## 6. Technologies Used

The project is developed using front-end web technologies:

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content. |
| CSS3 | Visual design, layout, animations, and responsive styling. |
| JavaScript | Application logic and interactive functionality. |
| Three.js | Three-dimensional visualization and interactive 3D elements. |
| Browser File API | Reading files selected by the user. |
| Blob API | Creating downloadable backup files. |
| JSON | Organizing and storing backup package information. |
| Base64 | Encoding file contents inside the backup package. |

The project runs in the browser and does not require a database or a dedicated backend server in its current version.

## 7. System Architecture and Workflow

The application follows a browser-based workflow:

```text
User
  |
  v
File Selection
  |
  v
JavaScript File Processing
  |
  v
Base64 Encoding
  |
  v
JSON Backup Generation
  |
  v
Download Backup Package
  |
  v
Disaster Simulation
  |
  v
Backup Import / Restore
  |
  v
Recovered File Downloads
```

This workflow demonstrates the fundamental relationship between data selection, backup creation, storage, and recovery.

## 8. Privacy and Data Security

Privacy is an important consideration in the current implementation.

- Selected files are processed locally in the browser.
- The project does not upload file contents to an external cloud storage service.
- Backup packages are generated and downloaded on the user's device.
- Users are responsible for keeping their downloaded backup packages safe.
- Sample files are recommended for demonstrations.

**Important:** The current application is an educational prototype, not a certified or production-ready backup solution.

## 9. Current Limitations

The practical laboratory demonstrates the basic backup and recovery process, but some infrastructure components are simulated.

Current limitations include:

- External drive, cloud, and remote server destinations are simulated.
- No actual cloud provider integration is implemented.
- No automatic synchronization with physical storage devices is implemented.
- Disaster scenarios modify the simulation state rather than executing real attacks.
- Restored files are downloaded rather than automatically written to their original directories.
- No user authentication or account management system is included.
- No scheduled or automatic backup service is included.
- No incremental or differential backup mechanism is included.
- No production-grade encryption or server-side storage infrastructure is included.

These limitations define the scope of the current educational version and provide opportunities for future development.

## 10. Installation and Usage

### Requirements

- A modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
- Internet access for loading externally hosted libraries used by the 3D environment.
- No additional software installation is required.

### Run Locally

1. Download or clone the repository.
2. Extract the project files if necessary.
3. Open the project folder.
4. Launch `index.html` in a modern browser.
5. Navigate through the educational sections.
6. Open the practical laboratory to test the backup and recovery workflow.

### Run Through GitHub Pages

The website can be published using GitHub Pages.

1. Create a new repository on GitHub.
2. Upload the project files.
3. Open **Settings**.
4. Select **Pages**.
5. Choose **Deploy from a branch**.
6. Select the `main` branch and the root directory.
7. Save the configuration.
8. Open the published website using the generated GitHub Pages URL.

## 11. Future Development Roadmap

Backup Lab can be extended into a more advanced backup management platform.

Potential future improvements include:

### Real Storage Integration
- Connect to real cloud storage services through official APIs.
- Support actual remote server backup destinations.
- Add local storage integration where browser permissions allow it.

### Advanced Backup Methods
- Full Backup.
- Incremental Backup.
- Differential Backup.
- Scheduled Automatic Backup.
- Backup Versioning and Retention Policies.

### Security Improvements
- Encryption of backup packages.
- Password-protected recovery.
- SHA-256 file integrity verification.
- Secure authentication and authorization.
- Detailed backup activity logs.

### Recovery Improvements
- Selective file restoration.
- Recovery previews.
- Backup history management.
- Recovery time measurement.
- Automatic backup verification.

### User Experience Improvements
- Interactive guided tutorials.
- More advanced 3D visualizations.
- Detailed operation reports.
- Improved accessibility.
- Additional language support.

These features represent proposed future improvements and are not part of the current implementation.

## 12. Project Structure

```text
Backup-Lab/
│
├── index.html
│   └── Main interactive website
│
├── README.md
│   └── English project documentation
│
└── README_AR.md
    └── Arabic project documentation
```

## 13. Academic Information

**University:** Başakşehir University  
**Faculty:** Faculty of Engineering and Technology  
**Department:** Software Engineering  
**Project:** Backup  
**Prepared by:** Sara Mostafa Al-Sukar  
**Supervised by:**  
- Dr. Mohammed Al-Mohammed
- Eng. Abdullah Al-Hajj Omar

---

## Conclusion

Backup Lab provides an interactive educational experience that connects data backup theory with practical demonstration.

Through file selection, backup package generation, disaster simulation, and file restoration, users can better understand how backup strategies contribute to data protection and recovery.

The project also establishes a foundation for future development toward a more advanced backup management system with real storage integrations, stronger security mechanisms, and automated recovery capabilities.

**Backup Lab — Protect Your Data, Preserve Your Work.**