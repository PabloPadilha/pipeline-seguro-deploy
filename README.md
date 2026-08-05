# 🚀 Guia de Setup de Ambiente Dev, Resolução de Impasses AWS & Troubleshooting Git/Linux

Este repositório documenta a preparação completa do ambiente de desenvolvimento no **Zorin OS (Linux)**, abrangendo a instalação e validação das ferramentas (**Docker**, **Terraform**, **AWS CLI**, **Python**, **GitHub CLI**), a resolução de bloqueios de conta junto à **AWS**, e o registro prático de **troubleshooting de permissões, SSH e Git**.

A proposta é registrar não apenas o ecossistema funcionando, mas também a documentação das análises de causa raiz e resoluções de problemas ocorridos durante a jornada.

---

## 📋 Sumário
- [Pré-requisitos do Ambiente](#-pré-requisitos-do-ambiente)
- [Status da Validação das Ferramentas](#-status-da-validação-das-ferramentas)
- [Resolução do Impasse com a AWS (Caso de Suporte)](#-resolução-do-impasse-com-a-aws-caso-de-suporte)
- [Troubleshooting & Resolução de Problemas no Linux/Git](#-troubleshooting--resolução-de-problemas-no-linuxgit)
- [Histórico Completo de Comandos do Terminal](#-histórico-completo-de-comandos-do-terminal)

---

## 🛠️ Pré-requisitos do Ambiente

| Ferramenta | Requisito Mínimo / Versão | Status no Ambiente |
| :--- | :--- | :--- |
| **Zorin OS** | Base Ubuntu 22.04 (Jammy) | Configurado |
| **Docker Engine** | Docker CE + Compose Plugin | `v29.7.1` (Permissão de não-root ativa) |
| **Terraform** | v1.x+ | `v1.15.8` |
| **AWS CLI** | v2.x | `v2.36.14` |
| **Python** | 3.10+ | `3.14.6` |
| **GitHub CLI (`gh`)** | Última estável | Configurado & Autenticado via SSH |
| **Conta AWS** | IAM Administrator | Ativa (`pp_administrator`) |

---

## ✅ Status da Validação das Ferramentas

### 1. AWS CLI & Credenciais IAM
```bash
$ aws sts get-caller-identity
{
    "UserId": "AIDA3URGRQIE6KHBOAYKE",
    "Account": "800018498057",
    "Arn": "arn:aws:iam::800018498057:user/pp_administrator"
}
```

### 2. Docker (Sem `sudo`)
```bash
$ docker ps
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

### 3. SSH & Autenticação GitHub
```bash
$ ssh -T git@github.com
Hi PabloPadilha! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 🚨 Resolução do Impasse com a AWS (Caso de Suporte)

Durante a fase de ativação da conta AWS e adição do método de pagamento (cartão Visa final `1234`), ocorreu um bloqueio temporário por razões de segurança.

### 📑 Resumo do Incidente (Caso ID: `178571328000685`)
* **Problema:** Erro *"Você atingiu o limite de tentativas para adicionar uma forma de pagamento. Tente novamente mais tarde."* após a primeira falha de verificação (retenção temporária de $1.00 USD).
* **Diagnóstico Inicial:** A operadora do cartão bloqueou a pequena transação de teste internacional por flag de segurança, estourando a taxa de tentativas no console AWS.
* **Ação Tomada:** 
  1. Contato com o banco emissor para autorização explícita de cobranças/verificações da AWS.
  2. Abertura formal de *Support Case* na categoria **Billing, Payment Issue** detalhando os horários de falha (`2026-08-02T22:35:49 UTC`), ID da transação e confirmação de liberação bancária.
* **Resultado:** O suporte da AWS acolheu a solicitação, explicou a natureza da autorização temporária de $1.00 USD e resetou a janela de tentativas para inserção da forma de pagamento.

<details>
<summary>🔍 Clique aqui para visualizar os detalhes do chamado e a interação com o suporte da AWS</summary>

### Detalhes do Chamado
* **ID do Caso:** `178571328000685`
* **Assunto:** Bloqueio temporário ao adicionar método de pagamento (Limite de tentativas atingido)
* **Categoria:** Billing, Payment Issue
* **Usuário:** `pablo_myemail@hotmail.com`

---

### 📩 Mensagem enviada ao Suporte AWS:
> **Service Name:** AWS Account Activation / Payment Method Verification  
> **Date and Amount:** 2026-08-02 / $1.00 USD (Authorization hold)  
> **Card Final:** 1234  
> 
> *Olá, equipe de suporte da AWS.*  
> *Estou tentando ativar minha conta com meu cartão Visa (final 1234), porém enfrentei os seguintes problemas:*  
> *Inicialmente, a verificação do cartão falhou (evento registrado em 2026-08-02 às 22:35:49 UTC).*  
> *Já entrei em contato com o banco emissor e o cartão está totalmente liberado e ativo para transações internacionais e de verificação.*  
> *Ao tentar atualizar/adicionar o método de pagamento novamente no console, passei a receber a seguinte mensagem de erro de bloqueio do painel: "Você atingiu o limite de tentativas para adicionar uma forma de pagamento. Tente novamente mais tarde."*  
> *Como o cartão já teve a liberação confirmada pelo banco, solicito a gentileza de:*  
> - *Resetar o limite de tentativas de adição de método de pagamento no meu painel;*  
> - *Auxiliar na liberação/ativação da conta.*  

---

### 📩 Resposta da AWS Support Team:
> *Olá,*  
> *Obrigado por entrar em contato com o AWS Support.*  
> *Sua conta está atualmente no fluxo de inscrição e a verificação do pagamento do seu cartão que termina em 1234 falhou. O erro "Você atingiu o limite de tentativas de adicionar uma forma de pagamento" é um bloqueio de segurança temporário que é ativado após várias tentativas fracassadas de verificação durante a configuração da conta.*  
> 
> ***Sobre a retenção de autorização de $1,00 USD:***  
> *A cobrança de USD 1,00 em seu extrato é uma retenção de autorização temporária usada para verificar se seu cartão é válido. Essa não é uma transação real e sua conta deve ser encerrada em alguns dias úteis.*  
> 
> ***Etapas para resolver:***  
> 1. *Verifique os detalhes do cartão com seu banco (endereço de cobrança, telefone e número).*  
> 2. *Confirme se seu banco aprovará as cobranças da AWS.*  
> 3. *Aguarde a redefinição do limite de tentativas para tentar adicionar o cartão novamente no console.*  

</details>

---

## 🛠️ Troubleshooting & Resolução de Problemas no Linux/Git

Durante o processo de automação via CLI e transição para autenticação SSH no GitHub, foram solucionados impasses comuns em ambientes de desenvolvimento:

<details>
<summary>🔍 Clique aqui para expandir a documentação detalhada de diagnósticos e soluções de erros</summary>

### 1. Redirecionamento de Histórico e Permissões (`Permissão negada`)
* **Sintoma:** O comando `history | grep ... > historico_setup.txt` falhava com erro de permissão negada.
* **Causa Raiz:** O terminal estava no diretório raiz `/home` (onde usuários comuns não têm permissão de escrita) em vez do diretório do usuário (`/home/fulano`). Além disso, `history` é um comando *builtin* do shell, não um executável externo compatível com `sudo`.
* **Solução:** Navegação para o diretório de destino (`cd ~/Documentos/pipeline-seguro-deploy`) e execução do redirecionamento no escopo do usuário comum.

### 2. Geração de Chave SSH em Escopo de Usuário Incorreto (`root` vs `fulano`)
* **Sintoma:** A GitHub CLI retornava `To get started with GitHub CLI, please run: gh auth login`, mesmo após o login ter sido efetuado.
* **Causa Raiz:** A chave SSH foi gerada logado como `root` (`/root/.ssh/`), enquanto a autenticação do `gh` havia sido realizada no perfil do usuário normal (`fulano`).
* **Solução:** Troca de contexto (`exit` do `root`), geração da chave ED25519 dentro do perfil correto (`/home/fulano/.ssh/id_ed25519`) e vinculo com o `gh`.

### 3. Falta de Escopos na API do GitHub (`HTTP 404: Not Found / admin:public_key`)
* **Sintoma:** Ao tentar enviar a chave via `gh ssh-key add`, a API do GitHub retornava erro `HTTP 404: Not Found` informando a falta de escopo.
* **Causa Raiz:** Por padrão, o login básico via web do `gh` não concede permissão de escrita em chaves SSH públicas por segurança.
* **Solução:** Atualização dos escopos do token com `gh auth refresh -h github.com -s admin:public_key`.

### 4. Bloqueio de Segurança do Git por Posse do Diretório (`dubious ownership`)
* **Sintoma:** O comando `git branch -M main` falhava exibindo `fatal: detected dubious ownership in repository`.
* **Causa Raiz:** O diretório do projeto havia sido manipulado com `sudo/root`, alterando o proprietário para `root:root`. O Git impede modificações por outros usuários para evitar vulnerabilidades.
* **Solução:** Restauração da posse da pasta para o usuário comum via `sudo chown -R fulano:fulano /home/fulano/Documentos/pipeline-seguro-deploy`.

### 5. Conflito de Diretório Aninhado com Nome de Branch (`error: 'main/' does not have a commit checked out`)
* **Sintoma:** Ao rodar `git add .`, o Git falhava apontando que a subpasta `main/` não possuía um commit.
* **Causa Raiz:** Existia uma pasta física residual chamada `main/` dentro do diretório, fazendo o Git interpretá-la erroneamente como um *submodule* aninhado sem repositório válido.
* **Solução:** Remoção da pasta física residual (`rm -rf main`), permitindo que `main` ficasse reservado unicamente como o nome da branch no Git.

</details>

---

## 📜 Histórico Completo de Comandos do Terminal

Abaixo encontra-se a extração de comandos de instalação, configuração e testes executados no terminal durante o setup e o troubleshooting do ambiente.

<details>
<summary>📂 Clique para expandir o histórico de comandos</summary>

```bash
# === Atualização de Repositórios & Instalações de Pacotes ===
sudo apt update
sudo apt install python3-venv python3-full -y
sudo apt install git -y
sudo apt install -y python3-pip python3-venv
sudo apt install nodejs npm -y
sudo apt install sqlitebrowser -y
sudo apt install default-jdk -y
sudo apt install maven gradle -y
apt install unzip -y
sudo apt install net-tools vim curl -y

# === Instalação do GitHub CLI (gh) via Repositório Oficial ===
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh -y

# === Configuração e Testes com Docker (Non-Root) ===
docker run -d -p 8080:8080 swaggerapi/swagger-editor
docker ps
curl http://localhost:8080
docker logs keen_greider
docker stop keen_greider
docker rm keen_greider

# === Configuração de Chaves SSH & GitHub CLI ===
ssh-keygen -t ed25519 -C "pablo_myemail@hotmail.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
gh auth refresh -h github.com -s admin:public_key
gh ssh-key add ~/.ssh/id_ed25519.pub --title "Notebook ZorinOS"
gh config set git_protocol ssh
ssh-T git@github.com

# === Resolução de Proprietário de Arquivo & Repositório Git ===
sudo chown -R fulano:fulano /home/fulano/Documentos/pipeline-seguro-deploy
rm -rf main
git branch -M main
git add .
git commit -m "docs: adiciona README.md completo e historico de setup/troubleshooting"
gh repo create pipeline-seguro-deploy --public --source=. --push
```

</details>
