# Workshift Manager | Escalas de trabalho em Python

[Português](#português) · [English](#english) · [Screenshots](#screenshots)

**Python · SQLite · Pandas · OpenPyXL · Tkinter**

## Português

Desenvolvi esta aplicação desktop para a gerência de um supermercado que precisava montar escalas semanais e mensais. A equipe cadastra cada pessoa uma vez, informa seu turno e suas folgas fixas e gera a escala do período para exportar em Excel. A aplicação funciona localmente.

### Como a escala é calculada

- **Semanal** gera sete dias consecutivos a partir da data informada, mesmo quando a semana atravessa o fim do ano.
- **Mensal** usa o mês inteiro da data escolhida, inclusive 29 de fevereiro em anos bissextos.
- Para cada dia, o sistema inclui quem está ativo e não tem folga naquele dia da semana. Mantém o turno cadastrado (Manhã ou Tarde). O filtro de turno é aplicado antes da exibição e da gravação.
- A geração segue regras fixas. A gerência continua responsável por verificar a cobertura de cada turno e ajustar o quadro de pessoas.

### Executar no Windows

Instale Git e Python com Tkinter. No PowerShell, execute os comandos da seção [Instalação / Setup](#setup). Na primeira execução, o aplicativo cria o banco local em `data/database.db`.

### Teste manual com dados fictícios

Use uma instalação de teste com banco vazio. Cadastre as duas pessoas abaixo ou importe uma planilha Excel da versão anterior com estes cabeçalhos.

| Nome | Cargo | Turno | Folga Fixa |
|---|---|---|---|
| Ana | Caixa | Manhã | domingo |
| Bruno | Caixa | Tarde | segunda |

1. Selecione **Semanal**, **Todos** e a data **28/12/2026**.
2. Gere a escala. Em 28/12 aparece apenas Ana. Em 03/01/2027 aparece apenas Bruno. Nos outros cinco dias aparecem os dois.
3. Exporte para `.xlsx`. Espere **12 linhas de dados** com as colunas Data, Nome, Cargo e Turno.
4. Para testar um mês bissexto, selecione **Mensal** e **01/02/2024**. Com os mesmos cadastros, o resultado esperado é **50 linhas**.

### Limitações e cuidados

- Cada geração acrescenta registros ao SQLite. Repetir a geração com os mesmos dados reproduz a escala e pode duplicar registros no banco. A exportação usa a tabela exibida na tela.
- A importação cria cadastros ativos. Revise os dados antes de importar novamente. Em **Folga Fixa**, separe os dias por vírgula ou barra. O turno legado Noite é convertido em Tarde.
- Mantenha bancos de dados e planilhas reais fora do repositório. Use dados fictícios em demonstrações.

## English

I built this local desktop application for a supermarket manager who needed weekly and monthly staff schedules. It uses each active employee's assigned shift and recurring days off to generate a roster and export it to Excel.

**Scheduling rules.** Weekly mode covers seven consecutive days starting on the selected date. Monthly mode covers the entire calendar month. The shift filter applies before display and storage. The manager reviews staffing coverage. The application does not balance shifts automatically.

**Try it.** Install Git and Python with Tkinter, then run the PowerShell commands below. The first launch creates `data/database.db`. With a fresh test database, enter the two fictional employees in the table above or import them from an Excel workbook. Select **Semanal**, **Todos** and **28/12/2026**. The exported workbook should contain 12 data rows through 3 January 2027. For **Mensal** and **01/02/2024**, expect 50 rows.

**Limitations.** Each run appends rows to SQLite. Repeating a run can duplicate stored entries even when the displayed roster is identical. Excel exports use the current view. Legacy imports create active employees and map night shifts to afternoon shifts. Keep employee records and private workbooks out of version control.

## Setup

```powershell
git clone https://github.com/NatanLuz/WorkshiftManager.git
cd WorkshiftManager
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m app.main
```

## Arquitetura / Architecture

| Código / Code | Responsabilidade | Responsibility |
|---|---|---|
| [main.py](app/main.py) | Inicialização e normalização de turnos | Startup and shift normalization |
| [ui.py](app/ui.py) | Cadastro, filtros e visualização | Tkinter forms, filters and roster view |
| [services.py](app/services.py) | Regras de escala, importação e exportação | Scheduling rules and Excel I/O |
| [models.py](app/models.py) | Colaboradores e registros de escala | Employee and schedule data classes |
| [database.py](app/database.py) | Conexão e tabelas SQLite | SQLite connection and schema |

## Screenshots

### Employee registration

![Employee registration screen](https://i.postimg.cc/ZKrMmcWv/Projeto-Pythontabelafolgamercado2.png)

### Weekly schedule generation

![Weekly schedule generation screen](https://i.postimg.cc/vBNv71c8/Projeto-Pythontabelafolgamercado.png)

## 👤 Author

**Natan Da Luz**

- LinkedIn: [linkedin.com/in/natandaluz](https://www.linkedin.com/in/natandaluz/)
- Portfolio: [portfolionatan.vercel.app](https://portfolionatan.vercel.app/)
- E-mail: [natandaluz01@gmail.com](mailto:natandaluz01@gmail.com)

## 📄 License

This project does not currently have a defined license.
