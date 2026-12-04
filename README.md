# ANALISTA-DE-DADOS

Meu repositório de estudos de **ciência de dados com Python**: baixar dados públicos,
limpar, analisar e gerar gráficos. O primeiro projeto usa dados abertos do **INSS**.

## Estrutura de pastas

```
ANALISTA-DE-DADOS/
├── data/
│   ├── raw/          # dados originais, do jeito que foram baixados (não editar!)
│   └── processed/    # dados já limpos, prontos para análise
├── notebooks/        # notebooks Jupyter com as análises passo a passo
│   └── 01_primeira_analise_inss.ipynb
├── src/              # funções Python reutilizáveis (vamos usar mais para frente)
├── requirements.txt  # lista de bibliotecas do projeto
└── README.md
```

> Os arquivos `.csv` **não** vão para o GitHub (veja o `.gitignore`). Cada pessoa
> baixa os dados de novo rodando o notebook.

## Como configurar o ambiente no VS Code (Windows)

### 1. Instale o que precisa (só uma vez)

- [Python 3](https://www.python.org/downloads/) — na instalação, **marque a opção "Add python.exe to PATH"**.
- [VS Code](https://code.visualstudio.com/).
- [Git](https://git-scm.com/download/win).
- No VS Code, instale as extensões **Python** e **Jupyter** (ambas da Microsoft).

### 2. Baixe o repositório

Abra o terminal do VS Code (`Ctrl + '`) e rode:

```powershell
git clone https://github.com/glauciorsilva/ANALISTA-DE-DADOS.git
cd ANALISTA-DE-DADOS
code .
```

### 3. Crie o ambiente virtual (venv)

O venv é uma "caixinha" só deste projeto, onde ficam as bibliotecas. Assim um projeto
não bagunça o outro.

```powershell
python -m venv .venv
```

### 4. Ative o venv

```powershell
.venv\Scripts\Activate.ps1
```

Deu certo se aparecer `(.venv)` no começo da linha do terminal.

> **Erro de "execução de scripts desabilitada"?** Rode uma vez o comando abaixo e
> tente ativar de novo:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```
>
> Se preferir usar o **Prompt de Comando (cmd)**, o comando de ativação é
> `.venv\Scripts\activate.bat`.

### 5. Instale as bibliotecas

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 6. Escolha o interpretador no VS Code

1. Aperte `Ctrl + Shift + P`.
2. Digite **Python: Select Interpreter**.
3. Escolha a opção que tem **`.venv`** no caminho.

### 7. Abra o notebook

Abra `notebooks/01_primeira_analise_inss.ipynb`. No canto superior direito, clique em
**Select Kernel** e escolha o `.venv`. Depois é só rodar as células com `Shift + Enter`.

## Primeiro projeto: análise de dados do INSS

O notebook `01_primeira_analise_inss.ipynb` passa por 8 etapas:

1. Preparar o ambiente
2. Baixar o CSV com `requests`
3. Carregar com `pandas`
4. Explorar os dados
5. Limpar os dados
6. Analisar (`value_counts` e `groupby`)
7. Fazer gráficos com `matplotlib`
8. Salvar o resultado em `data/processed`

### De onde vêm os dados

1. Entre em [dados.gov.br](https://dados.gov.br/) e pesquise **INSS**.
2. Escolha um conjunto de dados (por exemplo, benefícios concedidos) e um recurso em **CSV**.
3. Clique com o botão direito no botão de download, copie o link e cole na variável
   `URL` da etapa 2 do notebook.

Enquanto a `URL` não for trocada, o notebook cria um **CSV de exemplo** no mesmo
formato dos arquivos do governo, para você poder praticar desde já.

## Tecnologias

Python · pandas · matplotlib · requests · Jupyter
