# Ciberseguraça Santander 2025

# Objetivo

### Fornecer uma experiência prática e segura para compreensão dos riscos, técnicas e defesas relacionadas a ataques de força bruta contra mecanismos de autenticação. Ao final da aula, os participantes devem:

### - Entender os princípios de ataques de força bruta e força bruta baseada em dicionário.

### - Compreender os fatores que tornam sistemas vulneráveis (senhas fracas por exemplo).

### - Saber como configurar um laboratório isolado para testes.

### - Ser capaz de propor e implementar contramedidas defensivas apropriadas.

# Contexto Brute Force

### Brute Force é uma técnica de tentativa e erro para descobrir credenciais. Estudar essa técnica em ambiente controlado permite que profissionais aprendam a identificar vetores de ataque e a aplicar medidas preventivas sem comprometer terceiros.

# Materiais e ambiente de laboratório

### - Host: Máquina de desenvolvimento (seu laptop/desktop) isolada em rede local temporária.

### - Hypervisor: VirtualBox ou VMware Workstation/Fusion.

## VMs:

### - VM A (atacante): Kali Linux (ou similar) — ambiente de estudo.

### - VM B (alvo controlado): uma VM intencionalmente vulnerável (por exemplo, Metasploitable, OWASP Juice Shop, ou uma aplicação de teste que aceite credenciais definidas pelo instrutor).

### - Rede: rede NAT ou rede interna que não tenha acesso à internet pública—ouvir somente entre as VMs do laboratório.

### - Dados de teste: credenciais e contas criadas especificamente para a atividade.

### - Logs e snapshots: antes de qualquer experimento, criar snapshots para reverter alterações.

# Ética e legalidade

### - Só testar em ambientes controlados que você possui ou possuem autorização explícita para teste.

### - Não realizar qualquer atividade de intrusão contra sistemas de terceiros.

### - Documentar e comunicar descobertas de forma responsável se estiver testando ambientes empresariais (coordenar com o time de segurança).

### - Em caso de testes autorizados, seguir a política de divulgação responsável da organização.




