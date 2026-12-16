# Success Academy

**Offline Tuition Management Software for Windows**

Success Academy is a standalone desktop application for managing the day-to-day operations of a tuition centre. It brings student records, batches, enrollments, attendance, fee payments, receipts and reports into one application.

The application is designed to run locally on a Windows computer. Its Spring Boot backend and embedded H2 database run on the same machine, so normal use does not require an internet connection or a separately installed database server.

> **Distribution note:** End users should use the generated Windows installer (`Success-Academy-Setup.exe`) or the portable ZIP, when included in the release. They do not need the source code or development tools to run an already-packaged release.

---

## 📥 Download

Choose the version that best fits your setup (includes built-in H2 offline database—no internet required):

* **Windows Installer (`.exe`):** [Download v1.0.0 Installer](sha256:a61d1c9666caf988a00ba441febbb9e45a49f3e2d25888a0441055b0b30d1181)
* 

### 💡 How to Run
* **Installer:** Double-click the `.exe` file and follow the on-screen setup.


## Contents

- [Highlights](#highlights)
- [Features](#features)
- [Technology](#technology)
- [Application architecture](#application-architecture)
- [Windows installation](#windows-installation)
- [Portable ZIP](#portable-zip)
- [Local data and backups](#local-data-and-backups)
- [Developer setup](#developer-setup)
- [Building the Windows packages](#building-the-windows-packages)
- [Troubleshooting](#troubleshooting)
- [Security and privacy](#security-and-privacy)
- [Contributing](#contributing)
- [License](#license)

---

## Highlights

- **Offline-first:** Student and administration data is stored on the local computer.
- **No separate database installation:** Uses an embedded, file-based H2 database.
- **Windows desktop experience:** Electron provides the desktop window and application packaging.
- **Bundled runtime:** The release installer is intended to include the Java runtime and application dependencies.
- **Exports:** Student records can be exported to Excel; attendance and payment records support CSV export.
- **Receipts:** Generate PDF payment receipts.
- **Data protection:** Local database backup and restore support.

## Features

### Dashboard

Provides an at-a-glance view of key tuition-centre information, such as student and batch totals, attendance and payment summaries, and pending fees.

### Student management

- Add, view, edit and remove student records.
- Search and filter student records.
- Store student contact, parent contact, school, address, academic grade and admission information.
- Academic grade options in the Add Student form: **Grade 8, Grade 9, Grade 10, Grade 11 and Grade 12**.

### Student Excel export

Export student records to a genuine `.xlsx` workbook. The export feature supports the available export options in the application, including all students, selected students and filtered results.

The workbook is generated from saved student records and is intended to include readable headings, appropriate column widths, filters and date formatting.

### Batch management

Create and manage tuition batches, including their subject, teacher, grade, schedule, monthly fee and status.

### Enrollment management

Manage the relationship between students and batches. Existing duplicate-enrollment protections help prevent the same student from being enrolled in the same batch more than once.

### Attendance management

- Mark attendance for a selected batch and date.
- Record attendance statuses such as present, absent and late, where supported by the configured application.
- Search and filter attendance records.
- Export attendance records to CSV.

### Fees and payments

- Record monthly fee payments.
- View payment history and payment status.
- Track paid, partially paid and unpaid amounts.
- Identify outstanding balances and pending dues.
- Export payment records to CSV.

### PDF payment receipts

Generate PDF receipts using the saved payment and student information. Receipt details may include the receipt number, payment date, student and batch details, amount paid, balance, payment method and payment status.

### Reports

Review available student, attendance and payment summaries to support tuition-centre administration.

### Local backup and restore

Create backups of the local database and restore a previous backup using the application's backup and restore functionality. Keep an additional copy of important backups on a separate drive or secure storage location.

---

## Technology

| Component | Technology | Responsibility |
|---|---|---|
| Desktop shell | Electron | Windows desktop window and packaging |
| Backend | Java 17, Spring Boot | Application logic and local server |
| Web layer | Spring MVC, Thymeleaf | Existing application pages and request handling |
| UI | Bootstrap 5 | Layout and interface styling |
| Persistence | Spring Data JPA, Hibernate | Database access and object-relational mapping |
| Local database | H2, persistent file mode | Stores application data on the user's computer |
| Excel export | Apache POI | Generates `.xlsx` student exports |
| PDF receipts | OpenPDF (where configured) | Generates payment receipts |
| Build tools | Maven, npm, Electron Builder | Builds the backend and desktop packages |

> The packaged application is an Electron desktop application with a locally running Spring Boot backend. It is not a GraalVM-compiled native executable.

---

## Application architecture

```text
+----------------------------------------------+
|             Success Academy.exe             |
|                 Electron                     |
+------------------------+---------------------+
                         |
                         | localhost only
                         v
+----------------------------------------------+
|            Local Spring Boot server           |
|       Java 17 / Spring MVC / Thymeleaf        |
|       JPA / Hibernate / application logic    |
+------------------------+---------------------+
                         |
                         v
+----------------------------------------------+
|             Embedded H2 database              |
|       Persistent database file on disk       |
+----------------------------------------------+
```

The desktop application starts its local backend and waits for it to become ready before displaying the application. The backend is intended to bind to the local computer only; it is not a cloud service and does not automatically synchronize data with other computers.

---

## Windows installation

### Recommended: installer

1. Obtain `Success-Academy-Setup.exe` from the project's release or from the person distributing the software.
2. Run the installer on a supported Windows computer.
3. Follow the installation wizard.
4. Launch **Success Academy** from the Desktop or Start Menu shortcut.
5. On first launch, the application initializes its local database and required application directories.

A correctly packaged offline installer should include the application, Electron runtime, compatible Java runtime, backend JAR and required libraries. End users should not need to install Java, Node.js, Maven, H2, MySQL, PostgreSQL or Docker separately.

### System requirements

- Windows 10 or Windows 11, 64-bit.
- Sufficient free disk space for the application and local records.
- RAM and processor resources appropriate for running a Java desktop application.

An internet connection is not required for normal operation after receiving the complete installer. Windows may display a security or publisher warning if the installer is not code-signed; only install packages from a trusted source.

---

## Portable ZIP

If a portable ZIP package is provided:

1. Download `Success-Academy-Portable.zip`.
2. Extract the **entire** ZIP to a writable folder.
3. Open the extracted folder.
4. Run `Success Academy.exe`.

Do not copy only the EXE out of the extracted folder. Electron applications require their accompanying resources and runtime files.

The portable package uses the same local-data model as the installer. The database is stored in the user's application-data directory, not inside the ZIP package.

---

## Local data and backups

Success Academy uses an embedded H2 database in persistent file mode. The database is created and managed by the application; users do not need to install or administer a separate database server.

The current application data directory is designed to remain separate from the installation directory so that application upgrades do not overwrite user records. The existing internal data-directory name is retained for compatibility:

```text
%LOCALAPPDATA%\EduTrack\
    data\       # Persistent H2 database
    backups\    # Database backups
    logs\       # Backend and application logs
    config\     # Local configuration, if used
```

The software's visible product name is **Success Academy**. The internal `EduTrack` data-folder name is retained for compatibility with existing installations and data.

### Important data-handling notes

- Each computer has its **own independent local database**.
- Data entered on one computer is not automatically shared with another computer.
- To move data to another computer, use the application's backup and restore workflow.
- Back up the database regularly, especially before installing an application update.
- Do not manually edit, rename or delete H2 database files while the application is running.
- Do not place the live database inside `Program Files`, the installer folder or a synced folder unless the application has been specifically configured and tested for that use.
- During uninstall, choose to retain user data when the installer offers that option. Check the uninstaller's exact behaviour before removing an installation containing important records.

---

## Developer setup

These instructions are for contributors building the application from source. They are **not** required by end users installing a packaged release.

### Prerequisites

- Git
- JDK 17
- Maven, or the repository's Maven Wrapper
- Node.js and npm for the Electron portion
- Windows 10/11 64-bit for producing and validating the Windows installer

### Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

Replace the placeholders with the URL and directory name of your own repository.

### Build the Spring Boot backend

From the repository root, use the Maven Wrapper if it is present.

**Windows PowerShell:**

```powershell
.\mvnw.cmd clean package
```

**Linux or macOS:**

```bash
./mvnw clean package
```

If the project does not include the Maven Wrapper, use an installed Maven version:

```bash
mvn clean package
```

The executable JAR is normally written to `target/`. Use the actual JAR name and packaging configuration defined by the project.

### Build the Electron application

Open the Electron project directory (for example, `electron/`, if that is the directory in this repository):

```bash
npm install
npm run
```

`npm run` lists the scripts configured in `package.json`. Run the project's configured development or Windows packaging script. Build-script names can vary by repository, so use the scripts actually defined in the project's `package.json` rather than assuming a command name.

### Package the Windows release

Use the Electron Builder configuration already maintained by the project. The Windows release should package the Spring Boot JAR, compatible Java runtime, Electron resources and all required libraries.

The generated installer and portable ZIP are build artifacts. Their exact output names and locations are determined by the repository's Electron Builder configuration. Do not commit generated installers or local databases to the source repository unless the release process explicitly requires it.

---

## Troubleshooting

### Application does not open or reports that the local server failed to start

1. Close Success Academy and check that it is not already running in the background.
2. Reopen the application and allow the backend to initialize.
3. Inspect the backend log, if present:

   ```text
   %LOCALAPPDATA%\EduTrack\logs\edutrack-backend.log
   ```

4. Check whether another process is using the configured local server port.
5. Do not delete the database to attempt to fix a server-startup problem.

### Application takes a long time to start

The first launch, database initialization and a full backend restart can take longer than reconnecting to a backend that is already running. The application may support a background-server mode. If enabled, use the application's normal exit option to stop the backend completely.

### Database cannot be opened

- Confirm that the current Windows user can write to the application data directory.
- Check that another Success Academy process is not holding the database open.
- Review the backend log for the actual H2 error.
- Restore from a known-good backup if the database is damaged. Preserve a copy of the original database files before attempting recovery.

### Excel or PDF export fails

- Confirm that the destination folder exists and is writable.
- Close the exported file in Excel or another program if it is locked.
- Check available disk space.
- Review the application log for the export error.

---

## Security and privacy

- Application records are stored locally on the computer using the embedded database.
- The local Spring Boot server should listen only on `127.0.0.1` unless the application has been deliberately configured otherwise.
- Do not commit database files, student records, backups, logs, environment files, passwords, API tokens, signing keys or certificates to GitHub.
- Keep private configuration outside version control. Provide example configuration files with placeholder values only.
- Limit access to the Windows user account that owns the application data directory.
- Protect exported Excel files, PDF receipts and database backups because they may contain personal or financial information.
- A local database is not a substitute for backups or Windows account security.

---

## Contributing

Contributions and bug reports are welcome. Before submitting a change:

1. Create a feature branch.
2. Keep changes focused and avoid unrelated refactoring.
3. Test the existing modules affected by the change.
4. Do not include real student records, local databases, backups, logs or secrets.
5. Describe the change and the tests performed in the pull request.

---

## License

No license information is specified in this README. Add a license that the project owner has selected before redistributing the source code or accepting external contributions. Until a license is added, do not assume that the source code is available for unrestricted reuse.

---

**Success Academy** — offline tuition management, with records stored locally on your Windows computer.
