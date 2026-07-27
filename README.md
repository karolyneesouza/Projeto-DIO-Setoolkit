# Projeto-DIO-Setoolkit

# 🛡️ PoC: Simulação de Phishing com Social-Engineer Toolkit (SET)

## 📋 Sumário
- [Visão Geral](#-visão-geral)
- [Pré-requisitos](#-pré-requisitos)
- [Estrutura do Ataque](#-estrutura-do-ataque)
- [Passo a Passo de Execução](#-passo-a-passo-de-execução)
- [Análise de Resultados](#-análise-de-resultados)
- [Medidas de Mitigação](#-medidas-de-mitigação)

---

## 📋 Visão Geral

O **Social-Engineer Toolkit (SET)** é uma das ferramentas mais difundidas para simulação de ataques de engenharia social. Neste laboratório, utilizamos o módulo `Site Cloner` para criar uma cópia exata de uma interface de login e capturar as credenciais submetidas no formulário em tempo real.

---

## 🛠️ Pré-requisitos

- **Sistema Operacional:** Kali Linux, Parrot OS ou distribuição Linux compatível.
- **Permissões:** Acesso como superusuário (`root` ou `sudo`).
- **Rede:** Acesso à rede local do laboratório (ou IP público se configurado).
- **Dependências:** `setoolkit` instalado (`sudo apt install set`).

---

## 🏗️ Estrutura do Ataque

```text
[ Vítima / Usuário ]
       │
       │ 1. Acessa IP/URL falsa (ex: [http://192.168.1.50](http://192.168.1.50))
       ▼
[ Servidor SEToolkit ] ── 2. Clona HTML/CSS da página real
       │               ── 3. Escuta na porta 80
       │ 4. Submete credenciais (POST)
       ▼
[ Captura em Tempo Real ] ── 5. Exibe credenciais no Terminal
       │
       └─ 6. Redireciona o usuário para o site legítimo
```
 
## Passo a Passo de Execução

## 1. Inicialização da Ferramenta

 Abra o terminal do seu ambiente de testes e inicie o Social-Engineer Toolkit com privilégios elevados:
sudo setoolkit

### 2. Navegação nos Menus do SET

Siga a sequência de opções para selecionar o vetor de ataque de clonagem web:

| Etapa | Opção do Menu | Descrição |
| :--- | :--- | :--- |
| 1 | `1) Social-Engineering Attacks` | Acessa o módulo principal de engenharia social. |
| 2 | `2) Website Attack Vectors` | Seleciona vetores baseados em serviços web. |
| 3 | `3) Credential Harvester Attack Method` | Ativa o capturador de credenciais submetidas em formulários. |
| 4 | `2) Site Cloner` | Instrui o SET a clonar e servir um site dinamicamente. |

### 3. Configuração dos Parâmetros do Servidor

Após selecionar a opção `Site Cloner`, configure as variáveis de ambiente do ataque:

1. **IP do Ouvinte (POST Back IP):** Defina o IP local do atacante/auditores onde as credenciais serão entregues.
   ```text
   set:webattack> IP address for the POST back in Harvester/TABNABBING: 192.168.1.50

2. **URL Alvo para Clonagem:** Forneça a URL exata da página de login que será simulada.

   ```text
   set:webattack> Enter the url to clone: [https://exemplo-de-login.com](https://exemplo-de-login.com)

## 📊 Análise de Resultados (Execução)

Com o servidor ativo no laboratório:

1. O alvo acessa o endereço IP configurado (ex: `http://192.168.1.50`).
2. Ao submeter o formulário de login, o formulário envia uma requisição POST para o console do SET.
3. As credenciais são registradas no terminal em tempo real e salvas no diretório `/root/.set/reports/`.
4. O usuário é automaticamente redirecionado para a URL autêntica original, minimizando o impacto de detecção visual.

---

## 🛡️ Estratégias de Mitigação

Para proteger os usuários e a infraestrutura corporativa contra esse tipo de simulação:

* **Autenticação MFA/2FA:** Implementar Tokens Físicos (FIDO2/WebAuthn) para mitigar reaproveitamento de senhas.
* **Treinamento de Conscientização:** Capacitar equipes para verificar URLs, certificados SSL/TLS e domínios suspeitos.
* **Filtros de E-mail / SEG:** Configurar registros SPF, DKIM e DMARC rígidos e bloqueadores de phishing.
