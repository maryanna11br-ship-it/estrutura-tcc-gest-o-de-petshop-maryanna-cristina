HealthSched - Sistema de Agendamento Médico
Projeto de Conclusão de Curso (TCC) apresentado ao Curso Técnico em Desenvolvimento de Sistemas como requisito parcial para obtenção do título de Técnico em Desenvolvimento de Sistemas.
Sumário
-Sobre o Projeto
-Equipe (Autores)
-Funcionalidades Principais
-Tecnologias Utilizadas
-Arquitetura e Modelagem
-Como Executar o Projeto
-Documentação do TCC


Sobre o Projeto
O HealthSched é uma solução web desenvolvida para otimizar a gestão de consultas e horários em clínicas médicas de pequeno e médio porte. O sistema busca resolver problemas recorrentes na rotina de agendamento, como acúmulo de faltas de pacientes (absenteísmo), falhas na comunicação de confirmação e a ineficiência do agendamento manual via telefone ou planilhas.

Com o objetivo geral de digitalizar e simplificar a relação entre clínica, médicos e pacientes, a plataforma permite a marcação online autônoma de consultas 24/7, a gestão unificada da agenda dos profissionais de saúde e o envio automatizado de lembretes, proporcionando maior eficiência operacional e melhor experiência ao usuário.


Equipe (Autores)
-Aluno A - GitHub | LinkedIn
-Aluno B - GitHub | LinkedIn
-Aluno C - GitHub | LinkedIn

Orientador(a): Prof. Nome do Orientador


Funcionalidades Principais
Autenticação e Perfis de Acesso: Acesso diferenciado para Administrador, Recepcionista, Médico e Paciente.
Agendamento Online de Consultas: Escolha de especialidade médica, profissional, data e horário disponível.
Gestão da Agenda Médica: Painel para o profissional visualizar consultas diárias, alterar status (atendido, cancelado, em espera) e definir horários de atendimento/folgas.
Confirmação e Lembretes: Notificações automáticas via e-mail e/ou WhatsApp para confirmação prévia da consulta.
Prontuário/Histórico do Paciente: Registro simples do histórico de consultas e observações técnicas da consulta.
Módulo de Relatórios e Métricas: Gráficos de absenteísmo, especialidades mais procuradas e volume de atendimentos mensais.


Tecnologias Utilizadas
-Front-end: HTML5, CSS3, JavaScript, React.js (com Styled Components/Tailwind CSS).
-Back-end: Node.js (Express) / Python (FastAPI/Django) / PHP (Laravel).
-Banco de Dados: PostgreSQL / MySQL.
-Serviços Externos: Nodemailer (Envio de e-mails) e Twilio/WhatsApp API (Lembretes).
-Ferramentas e Design: Figma (Prototipagem UI/UX), Git, GitHub, Postman.


Arquitetura e Modelagem
-Modelo Entidade-Relacionamento (MER): 
-Diagrama de Casos de Uso: 
-Diagrama de Classe: 


Como Executar o Projeto
Pré-requisitos
Antes de começar, certifique-se de ter instalado em sua máquina:

-Git
-Node.js (v18 ou superior)
-Banco de Dados PostgreSQL ou MySQL
Passo a Passo
# 1. Clone este repositório
$ git clone https://github.com/usuario/healthsched.git

# 2. Acesse a pasta do projeto
$ cd healthsched

# 3. Instale as dependências do back-end e front-end
$ npm install
# ou
$ cd backend && npm install
$ cd ../frontend && npm install

# 4. Configure o arquivo de variáveis de ambiente (.env)
# Crie um arquivo .env na raiz/backend seguindo o exemplo do .env.example
# Defina as credenciais do banco de dados e chaves de envio de e-mail

# 5. Execute as migrações e popule o banco de dados
$ npm run db:migrate
$ npm run db:seed

# 6. Inicie a aplicação
$ npm run dev

O servidor local iniciará na porta :3000 (Front-end) e :5000 (Back-end API). Acesse: http://localhost:3000


Documentação do TCC
Acesse a documentação acadêmica do projeto nos links abaixo:

-Monografia Completa (PDF)
-Slides da Apresentação da Banca (PDF)
-Manual do Usuário (PDF)