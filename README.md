# Comandos do CMD - Uso técnico 👨🏽‍🔧

Vamos apresentar os comandos mais utilizados por técnicos na manutenção de hardware e software dentro do **CMD (Prompt de Comando do Windows)** na parte de administração, diagnóstico e automação.

---

## 🧼 Limpeza de Sistema

| Comando | Descrição |
|--------|-----------|
| `Cleanmgr` | Abre o utilitário de limpeza de disco (GUI) |
| `del /s /q %temp%\` | Apaga arquivos temporários do usuário atual |
| `rd /s /q %temp%` | Remove toda a pasta Temp |
| `prefetch` | Abre pasta de pré-carregamento (pode ser limpa) |
| `rd /s /q C:\Windows\Prefetch` | Apaga o conteúdo da pasta Prefetch | 

## 🧪 Diagnóstico de Sistema

| Comando | Descrição |
|-------|-----------|
| `sfc /scannow` | Verifica e repara arquivos corrompidos do sistema |
| `chkdsk /f /r` | Verifica o disco rígido e tenta reparar erros |
| `dism /online /cleanup-image /restorehealth` | Restaura a imagem do sistema Windows |
| `systeminfo` | Mostra informações detalhadas do sistema | 
| `msinfo32` | Abre informações do sistema em modo gráfico |

## 📶 Rede e Internet

| Comando | Descrição |
|----------|-----------|
| `ipconfig /all` | Exibe configurações completas da rede |
| `ipconfig /release` | Libera o endereço IP atual |
| `ipconfig /renew` | Solicita um novo endereço IP |
| `ipconfig /flushdns` | Limpa o cache DNS | 
| `netsh winsock reset` | Restaura o catálogo Winsock (corrige problemas de rede) | 
| `netsh int ip reset` | Redefine o protocolo TCP/IP |

## 🧩 Processos e Desempenho

| Comando | Descrição |
|--------|-----------|
| `tasklist` | Lista processos em execução | 
| `taskkill /F /PID [id]` | Força finalização de um processo |
| `resmon` | Abre o Monitor de Recursos (GUI) | 
| `perfmon /report` | Gera relatório de desempenho do sistema | 

## 🔐 Segurança e Usuários

| Comando | Descrição |
|--------|-----------|
| `net user` | Lista todos os usuários |
| `net user [usuário] *` | Altera a senha de um usuário | 
| `net user [usuário] /active:no` | Desativa um usuário | 
| `net localgroup administrators` | Lista usuários administradores |

## 📁 Sistema de Arquivos

| Comando | Descrição |
|--------|-----------|
| `attrib -h -s /s /d` | Remove atributos oculto/sistema de arquivos |
| `dir /a:h` | Lista arquivos ocultos no diretório | 
| `xcopy /s /e` | Copia diretórios com subpastas |
| `robocopy /mir` | Espelha diretórios (útil para backups) |

## 🛠 Comandos Avançados

| Comando | Descrição |
|--------|-----------|
| `diskpart` | manutenção e manipulação de discos e volumes |
| `bcdedit` | Gerenciador de boot do windows | 
| `reg` | Editor de Registro via linha de comando | 
| `tasklist` | Lista processos ativos |

---

# 📘 O que é um arquivo README.md?

## O que é o README.md?

O `README.md` é um arquivo de texto escrito em formato Markdown, geralmente utilizado para documentar projetos. Ele normalmente aparece na raiz de repositórios (como no GitHub) e serve como uma introdução ou manual do projeto.

## Para que ele serve?

O `README.md` serve para:

- Explicar o propósito de um projeto.
- Ensinar como instalar, configurar e usar o projeto.
- Listar comandos úteis, requisitos, dependências e autores.
- Ajudar outros desenvolvedores a entenderem rapidamente o funcionamento do projeto.

## Em quais contextos ele é mais usado?

- **Desenvolvimento de software** (em repositórios do GitHub, GitLab, etc).
- **Documentação de scripts** (por exemplo: scripts de manutenção em CMD ou PowerShell).
- **Projetos escolares ou acadêmicos** que envolvem código ou configurações técnicas.
- **Tutoriais** ou instruções para configurar ambientes e ferramentas.

---













