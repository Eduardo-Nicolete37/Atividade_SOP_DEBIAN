# Relatório de Implementação e Administração de Servidor de Arquivos Samba

Este projeto apresenta a configuração completa de um servidor de arquivos em ambiente **Linux (Debian)** utilizando o protocolo **Samba (SMB/CIFS)**. O objetivo principal foi implementar um sistema de compartilhamento de arquivos com controle de acesso baseado em diferentes níveis de privilégios (RBAC - Role Based Access Control).

---

## 1. Fase de Conectividade e Infraestrutura de Rede
Antes de iniciar as configurações de serviços, foi essencial validar a infraestrutura de rede entre as máquinas Virtuais (VMs). 

- **Identificação do Host:** No servidor, utilizou-se o comando `ip a` para identificar o endereço lógico da interface de rede, resultando no IP `10.0.2.4`.
- **Teste de Enlace:** No cliente, executou-se o utilitário `ping`. A resposta bem-sucedida confirmou que não havia bloqueios de firewall ou problemas de roteamento entre os nós da rede.

![Conectividade e IP](https://github.com/user-attachments/assets/2463e38b-e169-4cc3-9712-beeddc1887a5)

---

## 2. Gestão de Segurança e Contas de Usuário
A segurança do servidor foi reforçada através da segregação de contas. Os usuários foram criados no sistema operacional com o parâmetro `-s /sbin/nologin`, uma prática recomendada de *hardening* que impede que esses usuários realizem login local ou via SSH, limitando seu uso exclusivamente ao serviço Samba.

- **Sincronização de Senhas:** Após a criação no Linux, as contas foram adicionadas à base de dados do Samba através do comando `smbpasswd -a`, utilizando a senha padrão de laboratório `user123`.
- **Perfis Criados:** `admin_ti` (Administrador), `suporte_ti` (Técnico de Suporte) e `visitante_ti` (Visitante Externo).

![Criação de Usuários](https://github.com/user-attachments/assets/eaff008a-7eea-4fda-89f7-b78de825baf4)

---

## 3. Configuração do Serviço Samba (`smb.conf`)
A inteligência do compartilhamento reside no arquivo `/etc/samba/smb.conf`. Editamos a seção global e criamos o recurso `[Arquivos_TI]`. 

As diretivas aplicadas foram:
- **path**: Aponta para o diretório físico `/arquivos_ti`.
- **valid users**: Define quem pode tentar se autenticar (admin e suporte).
- **write list**: Atribui permissões de escrita (RW) apenas para o grupo de administração.
- **read list**: Força o acesso de "apenas leitura" (RO) para o perfil de suporte, independentemente das permissões da pasta no Linux.

![Configuração Samba](https://github.com/user-attachments/assets/e824fea6-e06e-4024-8f85-e09537dd17db)

---

## 4. Validação de Acesso: Perfil Administrador (`admin_ti`)
Para o teste prático, a máquina cliente utilizou o pacote `cifs-utils` para montar o volume remoto. O comando `mount -t cifs` foi executado vinculando as credenciais do `admin_ti`.

**Resultado:** O acesso foi concedido com sucesso. Foi realizado um teste de persistência criando o arquivo `relatorio.txt` através do comando `touch`. O servidor permitiu a escrita, confirmando o privilégio total do administrador.

![Teste Admin](https://github.com/user-attachments/assets/062baadc-b8e2-4de8-b92b-d3c578ca4fb2)

---

## 5. Validação de Acesso: Perfil Suporte (`suporte_ti`)
Nesta etapa, desmontamos a unidade e realizamos um novo login com o usuário `suporte_ti`. O objetivo era validar a restrição de escrita.

**Resultado:** O usuário conseguiu listar o arquivo criado anteriormente pelo administrador (sucesso na leitura), mas ao tentar executar uma operação de escrita (comando `touch` ou `mkdir`), o Samba retornou o erro **"Permission denied"**. Isso prova que as permissões granulares configuradas no passo 3 estão operacionais.

![Teste Suporte](https://github.com/user-attachments/assets/63bcecef-025b-467a-a263-2f102479c09c)

---

## 6. Persistência de Dados e Automontagem (`/etc/fstab`)
O mapeamento manual via comando `mount` é volátil e se perde após o reboot. Como desafio de autonomia, configuramos o arquivo `/etc/fstab` no cliente. 

Inserimos uma linha de instrução que permite ao Kernel montar automaticamente o compartilhamento CIFS durante o boot, utilizando as credenciais do administrador e definindo o conjunto de caracteres `utf8` para evitar erros de acentuação nos nomes dos arquivos.

![Configuração fstab](https://github.com/user-attachments/assets/c694ed6c-2b17-4b82-a2f6-6e12d8cfcf33)

---

## Conclusão
O projeto atingiu todos os requisitos propostos. Foi demonstrada a capacidade de configurar um servidor de arquivos profissional, garantindo que usuários diferentes possuam visões e capacidades diferentes sobre os mesmos dados. O uso do `fstab` finaliza a implementação garantindo a disponibilidade do serviço de forma transparente para o usuário final.
