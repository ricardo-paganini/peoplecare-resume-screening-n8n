# PeopleCare - Triagem de Currículos com n8n

Automação que recebe candidaturas por formulário, confere os pré-requisitos da vaga, usa IA (Claude) para avaliar o currículo e já encaminha cada candidato pro caminho certo: e-mail de retorno e registro numa planilha do Google.

![Fluxo no n8n](workflow.png)

---

## 1. Contextualização

A **PeopleCare** é uma operadora de planos de saúde (fictícia) com sede em **São Pedro, SP**. A empresa abriu uma vaga de **Analista de Dados Pleno**, presencial em São Pedro e com contratação **PJ**.

Hoje o RH faz a triagem na mão: abre currículo por currículo, confere se a pessoa mora na cidade e aceita PJ, lê a experiência e decide quem segue no processo. Com muitas candidaturas, esse trabalho toma tempo e o retorno pros candidatos demora.

## 2. Problema de negócio

> Como reduzir o tempo da triagem inicial de currículos, sem perder qualidade na avaliação e garantindo que todo candidato receba um retorno?

O que o RH precisa:
- Separar logo de cara quem não atende os pré-requisitos (cidade, regime PJ, formato do arquivo).
- Ter uma primeira avaliação técnica de cada currículo, com nota e justificativa.
- Mandar o retorno automático pros aprovados e reprovados.
- Ter tudo registrado numa planilha, já organizado por situação.

## 3. Solução: como o fluxo funciona

O fluxo foi montado no **n8n** e segue estas etapas:

1. **Formulário (Tally):** o candidato preenche nome, e-mail, celular, se mora em São Pedro, se aceita PJ e anexa o currículo.
2. **Webhook:** o Tally manda as respostas pro n8n assim que o formulário é enviado.
3. **Edit Fields:** organiza os dados do formulário em campos simples (nome, e-mail, celular, respostas, link, tamanho e tipo do arquivo).
4. **If (pré-requisitos):** o candidato só segue se:
   - mora em São Pedro = **Sim**
   - aceita PJ = **Sim**
   - o arquivo é **PDF**
   - o arquivo tem até **2 MB**

   Se algum item falhar, ele é registrado na aba **Fora dos requisitos** da planilha.
5. **HTTP Request:** baixa o PDF do currículo.
6. **Extract from File:** tira o texto do PDF.
7. **AI Agent (Claude Haiku 4.5 + Structured Output Parser):** avalia o currículo de acordo com a descrição da vaga e devolve um JSON com:
   - `score` (nota de 0 a 10)
   - `classificação`
   - `justificativa`
   - `pontos fortes` e `pontos atenção`
   - `perguntas entrevista`
8. **Switch (pela nota):**
   - **Aprovado (nota ≥ 8):** Wait → e-mail de aprovação (Gmail) → aba **Aprovados**
   - **Reprovado (nota < 7):** Wait → e-mail de retorno (Gmail) → aba **Reprovados**
   - **Revisar (nota entre 7 e 8):** vai direto pra aba **Revisar**, e o RH decide

O **Wait** antes do e-mail serve pra resposta não chegar no mesmo segundo do envio do formulário, o que pareceria pouco natural pro candidato.

## 4. Regras de negócio

**Pré-requisitos (filtro fixo, sem IA):**

| Regra | Condição para seguir |
|---|---|
| Residência | Mora em São Pedro, SP |
| Regime | Aceita contratação PJ |
| Formato do currículo | PDF |
| Tamanho do arquivo | Até 2 MB |

**Faixas de nota (Switch):**

| Nota | Caminho |
|---|---|
| 8 ou mais | Aprovado |
| De 7 até menos de 8 | Revisar |
| Menos de 7 | Reprovado |

**A IA avalia, mas quem decide é uma regra fixa pela nota.** O Switch olha só o `score`, e não o texto da classificação. Isso deixa a decisão previsível e fácil de auditar.

Nos testes isso fez diferença: num dos currículos a IA deu **nota 6.8** mas escreveu "revisar" na classificação. Como a regra é pela nota, o Switch mandou corretamente pra aba **Reprovados**.

## 5. Ferramentas utilizadas

- **n8n**: orquestração do fluxo
- **Tally**: formulário de candidatura
- **Claude Haiku 4.5 (Anthropic)**: avaliação dos currículos
- **Gmail**: e-mails de retorno
- **Google Sheets**: registro dos candidatos

## 6. Resultados

O fluxo foi testado com 4 currículos fictícios, um pra cada caminho:

| Currículo | Perfil | Caminho esperado | Resultado |
|---|---|---|---|
| `resume_strong.pdf` | Analista de dados com experiência em saúde, Power BI, SQL e n8n | Aprovado | ✅ Aprovado |
| `resume_medium.pdf` | Analista de BI no varejo, com Power BI, Excel e SQL, sem os diferenciais | Revisar | ✅ Revisar |
| `resume_weak.pdf` | Designer gráfica, sem Power BI | Reprovado | ✅ Reprovado |
| `resume_out_of_requirements.docx` | Candidato de Campinas, arquivo em Word | Fora dos requisitos | ✅ Fora dos requisitos |

Os 4 caminhos funcionaram de ponta a ponta: e-mails enviados e linhas registradas nas abas certas da planilha.

![Planilha com os resultados](sheet.png)

![E-mail de retorno](email.png)

**Ganho:** cada currículo é analisado pelo fluxo em **cerca de 10 segundos** em média, sem contar o tempo do Wait antes do e-mail. Com isso o RH não precisa mais ler todos os currículos: só olha os casos de **revisar** e os **aprovados** que vão pra entrevista.

## 7. Como reproduzir

### 7.1 Importar o fluxo
1. No n8n, crie um workflow novo e importe o arquivo `resume_screening.json`.

### 7.2 Criar as credenciais
Crie no n8n as credenciais abaixo e selecione cada uma nos nós correspondentes:
- **Anthropic** (nó *Anthropic Chat Model*)
- **Gmail** (nós *Send a message*)
- **Google Sheets** (nós *Append row in sheet*)

### 7.3 Criar a planilha
Crie uma planilha no Google Sheets com estas abas e colunas (a primeira linha é o cabeçalho):

| Aba | Colunas |
|---|---|
| Aprovados | data, nome, email, celular, classificacao IA, score, justificativa, perguntas entrevistas, currículo |
| Reprovados | data, nome, email, celular, classificacao IA, score, justificativa, currículo, perguntas entrevistas |
| Revisar | data, nome, email, celular, classificacao IA, score, justificativa, currículo |
| Fora dos requisitos | data, nome, email, celular, reside_sao_pedro, aceita_pj, currículo |

Depois, nos 4 nós *Append row in sheet*, troque `SEU_ID_DA_PLANILHA` pela sua planilha e selecione a aba certa.

### 7.4 Criar o formulário
1. Use o template: https://tally.so/templates/triagem-de-curriculo/wba0L3
2. Mantenha os campos **nesta ordem**, porque o fluxo lê as respostas pela posição:
   1. Nome completo
   2. E-mail
   3. Celular
   4. Reside em São Pedro? (Sim/Não)
   5. Aceita contratação PJ? (Sim/Não)
   6. Currículo (upload)
3. No n8n, copie a URL do nó **Webhook** (caminho `vaga`, método POST).
4. No Tally, vá em **Integrations → Webhooks** e cole essa URL.

![Formulário no Tally](tally_form.png)

### 7.5 Ajustar o tempo de espera
Abra os nós **Wait** e **Wait1** e defina quanto tempo esperar antes de mandar o e-mail.

### 7.6 Testar
Ative o fluxo e envie o formulário com os currículos da pasta `fake_resumes/`:

| Arquivo | Respostas no formulário | Resultado esperado |
|---|---|---|
| `resume_strong.pdf` | Sim / Sim | Aprovado (nota ≥ 8) + e-mail de aprovação |
| `resume_medium.pdf` | Sim / Sim | Revisar (nota entre 7 e 8) |
| `resume_weak.pdf` | Sim / Sim | Reprovado (nota < 7) + e-mail de retorno |
| `resume_out_of_requirements.docx` | Qualquer | Fora dos requisitos |

> Pro teste com o `.docx`, libere arquivos Word no campo de upload do Tally. Senão o próprio Tally barra o arquivo antes de chegar no n8n.

A nota vem da IA, então pode variar um pouco de um envio pro outro.

## 8. Próximos passos

- Agendar a entrevista automaticamente pros aprovados (ex.: Google Calendar).
- Ler os campos do formulário pelo nome da pergunta, e não pela posição, pra o fluxo não quebrar se a ordem mudar.
- Criar um dashboard com o funil de candidatos (recebidos, fora dos requisitos, aprovados, revisar, reprovados).

## 9. Estrutura do repositório

```
peoplecare-resume-screening-n8n/
├── README.md
├── .gitignore
├── resume_screening.json      # fluxo do n8n (sem dados fixados e sem credenciais)
├── workflow.png               # print do fluxo
├── sheet.png                  # print da planilha
├── email.png                  # print do e-mail
├── tally_form.png             # print do formulário
└── fake_resumes/              # currículos fictícios para teste
    ├── resume_strong.pdf
    ├── resume_medium.pdf
    ├── resume_weak.pdf
    └── resume_out_of_requirements.docx
```
