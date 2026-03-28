# Simulando Ataques com Medusa 🛡️⚔️

Este repositório contém a documentação de simulações de ataques de força bruta e reconhecimento realizadas em ambiente controlado, utilizando a ferramenta *Medusa* contra o sistema alvo *Metasploitable*.

## 🛠️ Configuração do Laboratório

Para a execução dos testes, foram configuradas as seguintes máquinas virtuais:

* *Kali Linux:* Distribuição focada em segurança ofensiva, utilizada como a máquina atacante.
  
  <img width="1919" height="954" alt="kali" src="https://github.com/user-attachments/assets/c1e486c7-65c1-4a9b-9abc-7c50b49daf41" />

* *Metasploitable:* Máquina Linux intencionalmente vulnerável, utilizada como o alvo (vítima).
  
  <img width="718" height="398" alt="metas" src="https://github.com/user-attachments/assets/98f04881-ee78-47ac-b826-73f25a059e1b" />

---

## 📂 Cenários de Ataque

### 1. Ataque de Força Bruta em FTP (File Transfer Protocol)
Ataque focado em obter credenciais de acesso ao serviço de transferência de arquivos.

1.  *Mapeamento de Rede:* Utilizamos o nmap para escanear IPs com portas abertas.
    * Resultado: Identificado o host 192.168.56.101 com serviços ativos.
      
    <img width="800" height="545" alt="passo1" src="https://github.com/user-attachments/assets/2ca066ca-a667-4f44-a390-f60c5d237b15" />

2.  *Identificação de Versão:* Uso do comando -sV para descobrir a versão exata do serviço.

    <img width="870" height="293" alt="passo2" src="https://github.com/user-attachments/assets/12d3862f-9118-4e79-b039-be3d8ff14557" />

4.  *Preparação de Listas:* Criação de wordlists com milhares (aqui somente algumas por motivos didáticos) de registros de nomes e senhas para tentativas massivas.
   <br><img width="463" height="278" alt="listas" src="https://github.com/user-attachments/assets/de5e3afe-cd8f-4c3b-8a27-46dd37ee1b11" />

5.  *Execução com Medusa:*
    bash
    medusa -h 192.168.56.101 -U usuarios.txt -P senhas.txt -M ftp -t 4
    
    * -h: Endereço do host alvo.
    * -U / -P: Listas de usuários e senhas.
    * -M: Módulo do serviço atacado (FTP).
    * -t: Quantidade de threads simultâneas.
      <br>
    <img width="972" height="429" alt="ataque" src="https://github.com/user-attachments/assets/61c5035b-5071-43f7-ba88-fff51f1026a2" />

6.  *Acesso ao Alvo:* Conexão final via terminal utilizando as credenciais identificadas.
   
    <img width="438" height="222" alt="ftp" src="https://github.com/user-attachments/assets/5cc892f2-e181-466d-91c5-12b7a93963f0" />

---

### 2. Brute Force em Formulários Web
Focado em descobrir credenciais através de páginas de login HTTP.

* *Análise do Alvo:* Acessamos 192.168.56.101/dvwa/login.php. Através da inspeção de rede (Network tab), identificamos os campos do formulário: username, password e Login.
  <img width="1919" height="913" alt="request" src="https://github.com/user-attachments/assets/38324961-0832-48d8-8f4b-bcab97ea63ec" />

* *Preparação:* Uso de listas de senhas comuns ou baseadas em padrões corporativos.
* *Execução:* Comando direcionado ao parâmetro da aplicação web.
    <img width="596" height="80" alt="comando" src="https://github.com/user-attachments/assets/32730e82-8007-47fb-bfad-9ac4957fca69" />

* *Sucesso:* Identificação da combinação que permite o bypass do login.
    <img width="1911" height="951" alt="invadido" src="https://github.com/user-attachments/assets/c4b0595e-f339-4610-8532-12d367d645f1" />


---

### 3. Password Spraying em SMB
Diferente do brute force tradicional, esta técnica tenta poucas senhas em muitos usuários para evitar o bloqueio de contas.

* *Enumeração:* Utilizamos o enum4linux -a para listar os usuários válidos no sistema alvo.
    <img width="1050" height="635" alt="enum4" src="https://github.com/user-attachments/assets/237d04f2-0ac3-4089-9168-3002012bb6bf" />
    <img width="359" height="590" alt="usernames" src="https://github.com/user-attachments/assets/18e8fec8-97bf-4a31-9f00-36c641318a10" />

* *Estratégia:* Cruzamos os usuários obtidos com senhas populares/vazadas.
* *Execução:* Rodada de testes para verificar combinações bem-sucedidas com baixo ruído de detecção.
  
    <img width="970" height="614" alt="ataque" src="https://github.com/user-attachments/assets/483afb8b-8702-4715-80a7-760345765279" />
    
* *Acesso:* Utilizar a combinação certa para acessar o serviço SMB.
  
    <img width="858" height="338" alt="acesso" src="https://github.com/user-attachments/assets/02ed455c-19fb-482c-a5cb-99847e0d0f36" />


---

## ⚠️ Considerações Finais

Embora eficazes em laboratório, ataques de força bruta são facilmente mitigados em sistemas bem configurados. As principais defesas incluem:

* *Senhas Fortes:* Dificultam o sucesso de wordlists genéricas.
* *Configuração de Portas:* Fechar serviços desnecessários.
* *Atualização de Sistemas:* Corrigir vulnerabilidades conhecidas nos serviços.
* *Monitoramento:* Identificar e bloquear IPs após múltiplas tentativas falhas (ex: Fail2Ban).
