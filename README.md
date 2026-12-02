## 📊 Dashboard Mercado Siderurgico Brasileiro

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.67.0-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas-3.1.1-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-2.5.5-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.11.2-11557C)](https://matplotlib.org/)
[![Plotly](https://img.shields.io/badge/Plotly-7.1.0-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Oracle Cloud](https://img.shields.io/badge/Oracle-Cloud%20Infrastructure-F80000?logo=oracle&logoColor=white)](https://www.oracle.com/cloud/)
[![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![HTTPS](https://img.shields.io/badge/HTTPS-TLS%20Enabled-success?logo=letsencrypt&logoColor=white)](https://letsencrypt.org/)
[![GitHub](https://img.shields.io/badge/GitHub-Version%20Control-181717?logo=github&logoColor=white)](https://github.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![SQLite](https://img.shields.io/badge/SQLite-Audit%20Log-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)

[![Streamlit Community Cloud](https://img.shields.io/badge/Deploy-Streamlit%20Community%20Cloud-FF4B4B?logo=streamlit&logoColor=white)](https://mercadosiderurgicobr.streamlit.app/)
[![Oracle Cloud Deployment](https://img.shields.io/badge/Deploy-Oracle%20Cloud-F80000?logo=oracle&logoColor=white)](https://mercadosiderurgicobr.duckdns.org/)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Publicado-success)](https://github.com/elissouza2023/DasboardExportacoesAco)

---


### 🎯 Objetivo
Demonstrar competências em **Análise de Dados** , **Visualização** **e Infraestrutura em Nuvem** aplicadas a um setor industrial estratégico.
  O projeto utiliza dados públicos do setor siderúrgico brasileiro, com tratamento e organização dos dados, visualizações interativas e disponibilização de uma aplicação web em duas plataformas de hospedagem.
  Também contempla práticas de administração Linux, segurança de infraestrutura e automação de implantação contínua (CI/CD).

---

### 🏭 Contexto dos Dados
- **Fonte oficial**: [Instituto Aço Brasil](https://www.acobrasil.org.br/site/estatistica-mensal)  
- **Período coberto**: Janeiro/2013 a Outubro/2026 (atualizado mensalmente)  
- **Granularidade**: Mensal (mil toneladas e indicadores percentuais).
- **Principais indicadores**:
  - Produção de aço bruto;
  - Produção de laminados planos e longos;
  - Vendas internas ;
  - Exportações (volume);
  - mportações (volume);
  - Consumo aparente;
  - Penetração de importações;
  - Saldo comercial (exportações - importações)
  - Taxa de conversão de laminados;
  - Participação das exportações sobre a produção;
  - Participação das vendas internas sobre a produção.

Os dados são originalmente disponibilizados em planilhas Excel (XLS/XLSX), passando por processos de tratamento, limpeza e organização antes de serem disponibilizados em arquivos CSV para utilização no dashboard.
---

### 🧱 Estrutura do Projeto

```

📦 dashboard-exportacoes-aco
│
📁 .github/
│   └── 📁 workflows/
│       └── 📄 main.yml
📁 data
├── 📁 raw # Planilhas originais baixadas
│   └── Performance-Mensal_2025*.*.xls
└── 📁 processed  # Dados Limpos
│    └── dados_siderurgia_limpos_2013_2025.csv
│    └── dados_siderurgia_limpos_2025.csv
📁 assets
└── logo.png
│   
📁 notebooks  
│   └── exploracao_dados.ipynb
│
├── 📄 app.py   
├── 📄 requirements.txt
├── 📄 README.md
├── 📄 .gitignore

```
---

### 📊 Funcionalidades Principais
- Gráficos interativos com Plotly (barras agrupadas + linhas secundárias)
- Filtros na lateral:
  - Seleção de múltiplos anos
  - Intervalo de datas
- Comparações chave:
  - Vendas internas vs Exportações (% de exportação)
  - Exportações vs Importações (saldo comercial)
  - Consumo aparente vs Vendas internas (pressão de importados)
- Preparado para evolução: automação mensal via n8n + GitHub Actions - Em elaboração

---

### 🛠️ Tecnologias Utilizadas
- **Linguagem**: Python 3.12
- **Manipulação de dados**: Pandas, NumPy
- **Visualização**: Plotly (interativo) e Matplotlib
- **Dashboard**: Streamlit
- **Versionamento**: Git + GitHub
- **Hospedagem**: Streamlit Cloud & Oracle Cloud (OCI)
- **Servidor web / Proxy reverso**: Nginx.
- **Gerenciamento de processos**: systemd
- **DNS**: DuckDNS
- **Certificado digital**: Let's Encrypt / Certbot
- **CI/CD**: GitHub Actions
- **Automação de implantação**: Python, Bash e GitHub Actions
- **Segurança de notificações**: HMAC-SHA256
- **Registro de notificações**: SQLite
  
---
### ☁️ Arquitetura Cloud 

O projeto foi disponibilizado em duas plataformas de hospedagem em nuvem, demonstrando diferentes alternativas de publicação e execução de aplicações Python:

- **Streamlit Community Cloud:** hospedagem simplificada e integrada ao GitHub, utilizando a infraestrutura gerenciada da própria plataforma.

- **Oracle Cloud Infrastructure (OCI):** implantação em máquina virtual Linux, com administração do servidor Ubuntu, configuração de rede, Nginx como proxy reverso, gerenciamento de processos com systemd, comunicação segura via HTTPS e automação da implantação via GitHub Actions.
---
### 🔄 CI/CD — Implantação Automatizada na OCI

O projeto utiliza GitHub Actions para automatizar a atualização da aplicação na VM Oracle Cloud sempre que uma alteração é publicada na branch main.

O processo utiliza um receptor de webhook próprio, desenvolvido em Python, evitando a necessidade de disponibilizar acesso SSH aos servidores de execução do GitHub Actions.

Fluxo de implantação
```mermaid
flowchart TD
    A["Desenvolvedor publica alteração"] --> B["GitHub - Branch main"]
    B --> C["GitHub Actions"]
    C --> D["Geração da assinatura HMAC-SHA256"]
    D --> E["HTTPS - Nginx"]
    E --> F["Receptor Python - DeployHook"]
    F --> G["Validação da assinatura e autorização"]
    G --> H["Script de implantação controlado"]
    H --> I["Git Pull --ff-only"]
    I --> J["Reinicialização via systemd"]
    J --> K["Dashboard atualizado na OCI"]
    A["Desenvolvedor publica alteração"] --> B["GitHub - Branch main"]
    B --> C["GitHub Actions"]
    C --> D["Geração da assinatura HMAC-SHA256"]
    D --> E["HTTPS - Nginx"]
    E --> F["Receptor Python - DeployHook"]
    F --> G["Validação da assinatura e autorização"]
    G --> H["Script de implantação controlado"]
    H --> I["Git Pull --ff-only"]
    I --> J["Reinicialização via systemd"]
    J --> K["Dashboard atualizado na OCI"]
````  
**Componentes de automação**

- GitHub Actions

- Acionamento automático por publicação na branch main;

- Uso de segredo armazenado em Repository Secrets;

- Geração de assinatura HMAC-SHA256;

- Envio de notificação autenticada por HTTPS.

- Receptor Python (DeployHook)

- Serviço independente gerenciado pelo systemd;

- Validação da assinatura HMAC-SHA256;

- Verificação do evento, repositório e branch autorizados;

- Controle de notificações duplicadas utilizando SQLite;

- Encaminhamento somente para um script de implantação previamente definido.

**Script de implantação**

- Execução com privilégios controlados;

- Validação da branch e do repositório;

- Verificação de alterações locais antes da atualização;

- Atualização por git pull --ff-only;

- Reinicialização do serviço Streamlit;

- Verificação do estado do serviço após a implantação.

**Segurança da automação**

- Comunicação externa protegida por HTTPS;

- Autenticação das notificações por HMAC-SHA256;

- Segredo armazenado no GitHub Actions Secrets e na VM, sem exposição no código-fonte;

- Serviço receptor executado com usuário Linux dedicado;

- Permissão sudo restrita ao script de implantação autorizado;

- Porta não exposta diretamente à internet;

- Porta SSH não precisa ser aberta aos endereços dos runners do GitHub.

A publicação no Streamlit Community Cloud permanece independente e continua vinculada ao repositório GitHub.
  
---
### 🔐 Segurança da Infraestrutura

A implantação utiliza camadas de proteção na infraestrutura de rede e no servidor Linux.

**1. Segurança de rede — OCI**

  - VCN dedicada ao projeto.

  - Subnet pública para disponibilização da aplicação.

  - Internet Gateway para conectividade externa.

  - Security List com regras específicas de entrada.

  - Acesso SSH restrito ao endereço IP público autorizado.

**2. Segurança no Ubuntu**

  - Regras de firewall com iptables.

  - Portas autorizadas conforme a necessidade do serviço.

  - Rejeição de conexões de entrada não contempladas pelas regras.

  - Portas não expostas diretamente à internet.

  - Aplicação Streamlit acessível externamente somente por meio do Nginx.

**3. Comunicação criptografada**

  - Certificado SSL/TLS emitido pela Let's Encrypt.

  - Instalação e configuração automatizadas pelo Certbot.

  - Nginx configurado para utilizar o certificado digital.

  - Renovação automática do certificado programada pelo Certbot.

**4. Gerenciamento da aplicação**

  - Serviço systemd para execução do Streamlit em segundo plano.

  - Inicialização automática habilitada com a inicialização do sistema.

  - Política de reinicialização automática do processo em caso de falha.

  - Aplicação executada em ambiente virtual Python (.venv).
    
  - Logs de serviços disponíveis pelo journalctl.

---
### ▶️ Como Executar Localmente

1. Clone o repositório:
   ```bash
    git clone https://github.com/seu-usuario/DasboardExportacoesAco.git

2.  Crie e ative um ambiente virtual
 ```bash
    python -m venv venv
    source venv/bin/activate      # Linux / macOS
    venv\Scripts\activate         # Windows
 ```

3.  Instale as dependências
 ```bash
    pip install -r requirements.txt
 ```
3. Execute o dashboard:
 ```bash
    streamlit run app.py
 ```

A aplicação poderá ser acessada localmente pelo endereço: http://localhost:8501

---
## ⚙️Gerenciamento da aplicação na OCI

Na infraestrutura Oracle Cloud, a aplicação é executada em uma máquina virtual Ubuntu e gerenciada pelo systemd, recurso do Linux que permite controlar serviços e configurar sua inicialização automática.

Essa configuração permite manter o dashboard em execução independentemente de uma sessão de terminal, além de facilitar sua administração e manutenção.

---

## 🔄 Próximos Passos (Evolução do Projeto)

- Automatizar a coleta mensal dos dados do Instituto Aço Brasil;

- Integrar n8n para processamento e atualização do dataset;

- Ampliar outros indicadores e KPIs do setor siderúrgico;

- Implementar persistência das regras de firewall;

- Avaliar OCI Bastion para administração segura da VM;

- Realizar testes de recuperação após reinicialização da instância;

- Executar testes de renovação do certificado HTTPS;

- Aprimorar monitoramento, logs e hardening do servidor.
  
---

## 👩‍💻 Sobre a Autora

Projeto desenvolvido por Elisângela de Souza, com foco em Análise de Dados aplicada ao setor siderúrgico, unindo interesses em:


- Análise de dados industriais
- Setor siderúrgico e commodities
- Visualização e storytelling com dados
- Automação de processos 
- Inteligência Artificial aplicada
- Engenharia e indústria
- Segurança da informação
- Infraestrutura e computação em nuvem (OCI)
- Desenvolvimento Python e tecnologias web
  
---

## 📌 Observação

Este projeto tem caráter educacional e demonstrativo, utilizando dados públicos disponibilizados pelo Instituto Aço Brasil e sem fins comerciais.

A infraestrutura foi implantada com foco em utilização de recursos gratuitos da Oracle Cloud, respeitando os limites e condições do programa aplicável.

O projeto demonstra a integração entre análise de dados, desenvolvimento Python, administração Linux, infraestrutura em nuvem, publicação de aplicações e práticas de segurança.

---

## ▶️ Deploy

- **Streamlit Community Cloud:** [mercadosiderurgicobr.streamlit.app](https://mercadosiderurgicobr.streamlit.app)
- **Oracle Cloud Infrastructure (OCI):** [mercadosiderurgicobr.duckdns.org](https://mercadosiderurgicobr.duckdns.org)

---
<p align="center" style="font-family: 'Monotype Corsiva', cursive; font-size: 12pt;">
  <em>"Da indústria à TI: conhecimento, gestão e segurança."</em>
</p>
