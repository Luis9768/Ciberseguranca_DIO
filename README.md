# 🛡️ Auditoria de Segurança e Ataques de Força Bruta com Medusa

## 📖 Sobre o Projeto
Projeto prático desenvolvido como parte do Bootcamp de Cibersegurança da Riachuelo e DIO. O objetivo é simular ataques de força bruta e password spraying em um ambiente de rede controlado, compreendendo as táticas ofensivas para fortalecer a defesa. 

Compreender essas vulnerabilidades na camada de infraestrutura e serviços é fundamental para quem desenvolve e protege aplicações backend, garantindo que plataformas complexas — como sistemas SaaS de barbearias ou gerenciadores de estoque — estejam blindadas contra invasões automatizadas.

## 🏗️ Ambiente de Laboratório (Setup)
O laboratório foi provisionado utilizando o hypervisor KVM/QEMU via `virt-manager` em ambiente Linux (modo NAT na rede `virbr0`), garantindo comunicação bidirecional para *Reverse Shells* e auditorias diretas.

* **Máquina Atacante:** Kali Linux (IP: `192.168.XXX.XX`)
* **Máquina Alvo:** Metasploitable 2 (IP: `192.168.XXX.XX`)
* **Ferramentas Utilizadas:** Nmap, Medusa, DVWA (Damn Vulnerable Web Application).

---

## 🚀 Execução dos Ataques Simulados

### 1. Ataque de Força Bruta no Serviço FTP
Após identificar a porta 21 (FTP) aberta no alvo via Nmap, utilizamos o Medusa para realizar um ataque de dicionário.

* **Comando Utilizado:**
  ```bash
  medusa -h 192.168.122.189 -u msfadmin -P /caminho/para/sua/wordlist.txt -M ftp

2. Automação de Tentativas em Formulário Web (DVWA)
Utilizando o serviço HTTP hospedado no Metasploitable 2, o ataque foi direcionado à página de login do DVWA.

Comando Utilizado:

Bash
medusa -h 192.168.XXX.XX -u admin -P /caminho/para/sua/wordlist.txt -M web-form -m DIR:/dvwa/login.php

3. Password Spraying em Serviço SMB
Em vez de testar várias senhas em um único usuário (o que pode gerar bloqueios), testamos uma senha comum contra uma lista de usuários mapeados no serviço de compartilhamento de arquivos do Windows/Samba.

Comando Utilizado:

Bash
medusa -h 192.168.XXX.XX -U /caminho/para/users.txt -p senha_fraca123 -M smbnt

🛡️ Medidas de Mitigação e Boas Práticas
Para proteger servidores e aplicações (como APIs em Spring Boot) contra os ataques demonstrados acima, as seguintes políticas devem ser implementadas:

Bloqueio de Contas (Account Lockout): Configurar o sistema para bloquear o usuário temporariamente após um número 'X' de tentativas de login falhas (ex: Fail2Ban no Linux).

Políticas de Senhas Fortes: Exigir comprimento mínimo, caracteres especiais e proibir senhas baseadas em dicionários conhecidos.

MFA (Autenticação Multifator): Implementar verificação em duas etapas em sistemas web e acessos remotos críticos.

Rate Limiting: Em aplicações backend, limitar a quantidade de requisições por IP na rota de login para inviabilizar a velocidade de ataques automatizados de ferramentas como o Medusa.

Desativação de Serviços Obsoletos: Se protocolos como FTP ou SMBv1 não forem estritamente necessários, eles devem ser desativados e substituídos por alternativas seguras (como SFTP).

***

### Como prosseguir agora:
1. Abra o terminal do seu Kali Linux.
2. Crie um arquivo de texto simples (ex: `senhas.txt`) e coloque algumas palavras nele, incluindo a senha `msfadmin` (que é a padrão do Metasploitable).
3. Rode os comandos do Medusa apontando para o arquivo que você criou e para o IP `192.168.122.189` do alvo.
4. Tire *prints* (capturas de tela) do seu terminal mostrando a ferramenta quebrando a senha.
5. Suba tudo isso pro seu GitHub!

Pode mandar ver nos testes. Se o Medusa der algum erro de sintaxe durante o uso prático, cola o erro aqui que a gente resolve rapidinho!
