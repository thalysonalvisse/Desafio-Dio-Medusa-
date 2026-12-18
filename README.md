# Desafio-Dio-Medusa-
Compreender ataques de força bruta

Simulação de Ataques de Força Bruta com Medusa (Kali Linux + Metasploitable 2)

Projeto prático de segurança ofensiva e defensiva em ambiente isolado, utilizando **Kali Linux** e **Medusa** contra **Metasploitable 2** (`192.168.56.101`) para simular cenários de autenticação em FTP, SMB e aplicação web (DVWA), registrar falhas de execução e analisar medidas de prevenção.

 Este repositório foi desenvolvido exclusivamente para fins académicos e de avaliação prática em segurança da informação. Todos os testes foram executados em máquinas virtuais locais isoladas (rede Host-Only), sem qualquer interação com sistemas externos ou de produção.

 Arquitetura do Laboratório
- Atacante: Kali Linux (Medusa v2.3, `smbclient`, Firefox DevTools)
- Alvo: Metasploitable 2 (`192.168.56.101`, rede Host-Only no VirtualBox)
  - FTP (`vsFTPd 2.3.4`)
  - SMB (`Samba 3.0.20-Debian` / módulo `smbnt`)
  - Aplicação web DVWA (`/dvwa/login.php`)

## Estrutura do Repositório
.
├── README.md
├── wordlists/
│   ├── smb_users.txt
│   ├── senhas_spray.txt
│   ├── users.txt
│   └── pass.txt
└── images/
    ├── 01-dvwa-devtools.png
    ├── 02-ftp-login.png
    ├── 03-smb-enum.png
    ├── 04-smb-spray.png
    └── 05-dvwa-painel.png

    Cenários Executados
1. FTP — Validação de acesso
Após identificação de credenciais (msfadmin), o acesso foi validado via cliente FTP:

Bash
ftp 192.168.56.101
Evidência: 230 Login successful no vsFTPd 2.3.4 (images/02-ftp-login.png).

2. SMB — Enumeração e Password Spraying
Enumeração de partilhas e utilizadores, criação de listas e execução de password spraying com Medusa:

Bash
smbclient -L //192.168.56.101 -U msfadmin
echo -e "user\nmsfadmin\nservice" > wordlists/smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > wordlists/senhas_spray.txt
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt -t 2 -T 50
Evidências: images/03-smb-enum.png e images/04-smb-spray.png (credencial msfadmin validada com acesso a ADMIN$).

3. DVWA — Inspeção de formulário e acesso ao painel
Inspeção da requisição POST (username, password, Login) no DevTools em http://192.168.56.101/dvwa/login.php (images/01-dvwa-devtools.png).

Validação de sessão autenticada na aplicação (images/05-dvwa-painel.png).

Pendências, Limitações e Lições Aprendidas
Devido as atualizações do Oracle Virtual Box, o modo como faz as 2 VM's se comunicarem entre si mudou, adquiri conhecimento em como manusear e configurar a comunicação entre elas.

Maior parte de meu tempo foi entendendo o funcionamento de VM no qual eu não tinha muita prática, desde configuração de uma a configiração da rede.

Vou levar pra todas as áreas que atuo a questão de segurança pois, já tinha o entendimento de que era importante, mas não sabia de como era de "fácil acesso" obter essas informações.

Recomendações de Mitigação
Gestão de credenciais: Eliminar palavras-passe padrão (msfadmin, password, 123456), impor complexidade e restringir partilhas administrativas (ADMIN$).

Defesa contra força bruta: Aplicar rate limiting, bloqueio temporário/backoff progressivo, CAPTCHA em logins web e regras de Fail2Ban/IDS.

Hardening de serviços: Substituir FTP em texto claro por SFTP, manter Samba e pacotes atualizados e segmentar redes de laboratório.

Monitorização: Configurar alertas para picos de 401/403, falhas repetidas de autenticação e enumeração de utilizadores.

<img width="1597" height="830" alt="teste de login" src="https://github.com/user-attachments/assets/cf938022-95ec-4ef4-b742-d63419fd2832" />
<img width="1158" height="648" alt="tentando login na aplicacao web" src="https://github.com/user-attachments/assets/33a38958-483e-4f76-876e-b88b00db2352" />
<img width="1321" height="680" alt="credenciais validas" src="https://github.com/user-attachments/assets/a66d047f-b0f4-40da-a8d9-9eab4e3b957c" />
<img width="1590" height="815" alt="acesso completo ao painel" src="https://github.com/user-attachments/assets/0b71a0d9-308b-4ca7-ba87-cb02eb33c8d6" />
<img width="1590" height="815" alt="enumeracao de usurarios" src="https://github.com/user-attachments/assets/1b922bbb-c143-4fb2-95c4-469615df079b" />
<img width="1590" height="815" alt="atk smbnt e passwordspraying e criacao de lista via enumeracao" src="https://github.com/user-attachments/assets/98865979-02f5-45bc-888c-03e323b52c49" />
<img width="1590" height="815" alt="login com usuario com sucesso" src="https://github.com/user-attachments/assets/932d8c26-15e8-48bd-ad6b-22af0f413db6" />
<img width="1152" height="648" alt="adiconando ip com lista de usua e senha porta ftp para o ataque" src="https://github.com/user-attachments/assets/f42d9342-9a6c-4bd7-aec4-78cf4aad25d6" />
<img width="1152" height="648" alt="mudando para abnt2 e criação de possiveis usuarios e senhas" src="https://github.com/user-attachments/assets/4a707e58-795d-4c88-93e9-e1de9f701bd1" />
<img width="1152" height="648" alt="as várias tentativas do medusa e onde ele localizou com sucesso o usiario e senha" src="https://github.com/user-attachments/assets/a6f74997-3c7f-422b-b709-e0ec17fb6707" />
<img width="1152" height="648" alt="login com usurio e senha localizados pelo medusa" src="https://github.com/user-attachments/assets/9157ad65-d54c-4084-abe4-ab709cd4dd18" />
<img width="1152" height="648" alt="login com usurio e senha localizados pelo medusa clean" src="https://github.com/user-attachments/assets/89dc1734-8493-4c05-8f81-09b6936e09f9" />

