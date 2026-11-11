# Workshift Manager — Work Schedule Generator

## 📖 About the project

**Workshift Manager** is a desktop application developed in Python, with a graphical interface built with Tkinter and local persistence using SQLite. Its goal is to automate the creation and management of weekly and monthly work schedules, making it easier to organize employees and reduce manual processes.

Schedule generation uses deterministic rules: it considers the shift, days off, and selected period without using randomness. Therefore, the same input data produces consistent and predictable results.

The project has an architecture with separate responsibilities for the interface, business rules, models, and data access. Since data remains stored locally and there is no integration with external APIs, the application does not expose information through remote services.

## ✨ Features

### Employee management

- Employee registration with name, position, shift, days off, and status;
- employee editing and deletion;
- Morning and Afternoon shift definition;
- days-off configuration;
- employee activation and deactivation.

### Schedule generation and viewing

- Automatic generation of weekly or monthly schedules;
- period selection by start date in `DD/MM/YYYY` format;
- automatic application of days off;
- deterministic distribution without randomness;
- schedule organization by day;
- shift filtering;
- table display using TreeView;
- visual highlighting of shifts.

### Import and export

- Schedule export to Excel (`.xlsx`);
- data import from the previous version (v1);
- automatic normalization of imported legacy data.

## 🖼️ Screenshots

### Employee registration

![Employee registration screen](https://i.postimg.cc/ZKrMmcWv/Projeto-Pythontabelafolgamercado2.png)

### Weekly schedule generation

![Weekly schedule generation screen](https://i.postimg.cc/vBNv71c8/Projeto-Pythontabelafolgamercado.png)

## 🚀 Technologies

- Python 3.x;
- Tkinter for the graphical interface;
- SQLite and the built-in `sqlite3` module for local persistence;
- Pandas for data manipulation;
- OpenPyXL for generating Excel files.

## ⚙️ How to run

### Prerequisites

- Python 3.x installed;
- PowerShell terminal;
- project source code available locally.

### Create the virtual environment

From the directory containing the project, run:

```powershell
cd workshift-manager

python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Install the dependencies

```powershell
pip install -r requirements.txt
```

### Run the application

```powershell
python -m app.main
```

## 📂 Project structure

The application separates the graphical interface, models, business rules, and data persistence:

```text
workshift-manager/
├── app/
│   ├── main.py
│   ├── ui.py
│   ├── models.py
│   ├── services.py
│   └── database.py
├── data/
│   └── database.db
├── assets/
├── README.md
└── requirements.txt
```

- `app/main.py`: application entry point;
- `app/ui.py`: graphical interface and user interaction;
- `app/models.py`: entity representation;
- `app/services.py`: business rules, schedule generation, export, and import;
- `app/database.py`: SQLite persistence operations;
- `data/database.db`: local database;
- `assets/`: resources used by the application;
- `requirements.txt`: dependencies required to run the application.

## 👤 Author

**Natan Da Luz**

- LinkedIn: [linkedin.com/in/natandaluz](https://www.linkedin.com/in/natandaluz/)
- Portfolio: [portfolionatan.vercel.app](https://portfolionatan.vercel.app/)
- E-mail: [natandaluz01@gmail.com](mailto:natandaluz01@gmail.com)

## 📄 License

This project does not currently have a defined license.
