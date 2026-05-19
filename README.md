# 🏥 Sistema Hospitalar em Python

Projeto completo desenvolvido em Python, simulando o funcionamento de um sistema de gestão hospitalar e clínicas. Criado com foco total em **Programação Orientada a Objetos (POO)**, aplicando na prática os conceitos de **Herança, Encapsulamento, Polimorfismo e Tratamento de Exceções**. O sistema é robusto, seguro e conta com todas as funcionalidades necessárias para cadastrar, gerenciar e emitir relatórios de atendimentos, médicos e pacientes.

---

## 📋 Sobre o Projeto

O Sistema Hospitalar foi desenvolvido para facilitar o dia a dia de unidades de saúde, organizando o cadastro de pessoas e o agendamento de consultas de forma simples, prática e segura. Todo o código foi estruturado usando classes e objetos, o que torna ele muito mais organizado, fácil de entender e de atualizar.

Ele foi pensado para não quebrar em nenhuma situação, possuindo validação de dados em todos os campos: não aceita letras onde é número, não aceita idades impossíveis, não aceita campos vazios e verifica todas as regras de negócio para garantir que o cadastro e o agendamento sejam feitos corretamente.

É um projeto que serve tanto para estudo avançado da linguagem Python quanto como base para sistemas reais de gestão em saúde.

---

## ⚙️ Funcionalidades Completas

✅ **Cadastro de Médicos**:
   - Registro com nome completo, idade, especialidade, número do registro (CRM) e contato.
   - Validação para garantir que o CRM seja único e não duplicado.
   - Controle de disponibilidade e carga horária do profissional.

✅ **Cadastro de Pacientes**:
   - Registro com nome completo, idade, endereço, telefone, histórico de doenças e alergias.
   - Validação rigorosa de idade (apenas valores válidos entre 0 e 120 anos).
   - Validação de campos: não permite nome vazio, telefone com formato errado ou dados incompletos.

✅ **Agendamento de Consultas**:
   - Ligação automática entre **Paciente** e **Médico** cadastrados no sistema.
   - Escolha de data, horário e tipo de atendimento (Consulta, Exame, Retorno, Emergência).
   - Verificação de conflito: não deixa agendar dois atendimentos para o mesmo médico no mesmo horário.
   - Verificação de disponibilidade do médico.

✅ **Validação de Dados Blindada**:
   - Tratamento de erros com `try/except`: sistema não fecha se o usuário digitar algo errado.
   - Bloqueio de valores negativos ou inválidos em campos como idade, peso, altura.
   - Formatação correta de telefones, datas e documentos.

✅ **Gerenciamento de Atendimentos**:
   - Registro do status da consulta: *Agendada, Realizada, Cancelada ou Remarcada*.
   - Campo para observações, diagnóstico e receituário médico.

✅ **Relatórios Completos**:
   - 📋 **Relatório de Médicos**: Lista todos os profissionais, suas especialidades e quantidade de atendimentos realizados.
   - 📋 **Relatório de Pacientes**: Lista todos os pacientes cadastrados, seus dados e histórico de consultas.
   - 📋 **Relatório de Consultas**: Lista completa de todos os agendamentos, filtrável por data, médico ou paciente.
   - 📋 **Estatísticas**: Contagem total de atendimentos, atendimentos por especialidade e taxa de ocupação.

✅ **Sistema de Busca e Filtro**:
   - Busca rápida por nome do médico, nome do paciente ou número de registro.
   - Filtro de consultas por período ou situação.

✅ **Menu Interativo e Amigável**:
   - Interface de texto organizada, com opções numeradas e mensagens claras de aviso ou confirmação.

---

## 🧬 Conceitos de Orientação a Objetos Aplicados

🔹 **Herança de Classes**:
   - Criação de uma classe base `Pessoa`, que é herdada pelas classes `Medico` e `Paciente`, reaproveitando atributos e métodos, evitando código repetido.

🔹 **Encapsulamento**:
   - Atributos protegidos (com `_` ou `__`), garantindo que os dados só possam ser alterados através de métodos específicos e seguros, mantendo a integridade das informações.

🔹 **Métodos e Comportamentos**:
   - Cada classe tem suas próprias ações: `Medico` tem `atender_paciente()`, `Paciente` tem `cadastrar_historico()`, `Consulta` tem `realizar_atendimento()`.

🔹 **Tratamento de Exceções**:
   - Captura de erros de entrada de dados, erro de conversão de tipos e regras de negócio, garantindo estabilidade total do sistema.

🔹 **Associação de Classes**:
   - A classe `Consulta` associa objetos das classes `Medico` e `Paciente`, formando a estrutura real do atendimento.

---

## 📊 Regras de Negócio Implementadas

🔹 **Idade**: Aceita apenas valores entre 0 e 120 anos.
🔹 **CRM Único**: Não permite cadastrar dois médicos com o mesmo número de registro.
🔹 **Agendamento**: Um médico não pode ter duas consultas marcadas para o mesmo dia e horário.
🔹 **Dados Obrigatórios**: Nenhum cadastro é concluído se campos essenciais estiverem vazios.
🔹 **Status**: Uma consulta só pode ser marcada como "Realizada" se estiver como "Agendada".
🔹 **Valores**: Não aceita valores negativos em campos de idade, peso ou altura.

---

## 🚀 Tecnologias Utilizadas

- **Python 3.x**: Linguagem de programação principal.
- **Programação Orientada a Objetos**: Base de toda a estrutura do sistema.
- **Estruturas de Dados**: Listas, Dicionários e Objetos para armazenar e organizar os cadastros.
- **Estruturas de Controle**: `if/else`, `while`, `for` para controle de fluxo e validações.
- **Tratamento de Erros**: `try`, `except`, `else`, `finally` para segurança dos dados.
- **Formatação de Saída**: Exibição organizada, alinhada e clara dos relatórios.

---

## 📂 Estrutura Completa do Projeto

Sistema_Hospitalar/
├── sistema_hospitalar.py  # Arquivo principal com todas as classes e execução
├── dados/                 # (Pasta opcional) Arquivos para armazenar dados em texto
└── README.md              # Esse arquivo de documentação completa


### 📄 Detalhamento das Classes:

📌 **Classe `Pessoa` (Classe Mãe / Base)**
- Atributos: `nome`, `idade`, `endereco`, `telefone`.
- Métodos: `validar_dados()`, `exibir_dados()`.
- *Responsável por armazenar e validar dados comuns a médicos e pacientes.*

📌 **Classe `Medico` (Herda de `Pessoa`)**
- Atributos adicionais: `crm`, `especialidade`, `carga_horaria`, `atendimentos_realizados`.
- Métodos específicos: `definir_horario()`, `calcular_media_atendimentos()`.
- *Regras específicas para profissionais de saúde.*

📌 **Classe `Paciente` (Herda de `Pessoa`)**
- Atributos adicionais: `historico_doencas`, `alergias`, `tipo_sanguineo`.
- Métodos específicos: `adicionar_historico()`.
- *Armazena informações sensíveis e importantes para o atendimento.*

📌 **Classe `Consulta`**
- Atributos: `medico`, `paciente`, `data`, `horario`, `tipo_atendimento`, `status`, `observacao`.
- Métodos: `agendar()`, `realizar()`, `cancelar()`, `gerar_relatorio()`.
- *Responsável por toda a lógica do agendamento e vínculo entre médico e paciente.*

📌 **Classe `SistemaHospitalar`**
- Atributos: lista de `medicos_cadastrados`, lista de `pacientes_cadastrados`, lista de `consultas_agendadas`.
- Métodos: `menu_principal()`, `cadastrar_novo_medico()`, `cadastrar_novo_paciente()`, `agendar_nova_consulta()`, `emitir_relatorios()`.
- *Classe que controla tudo, gerencia os cadastros e a interação com o usuário.*

---

## 🖥️ Como Executar

1. **Pré-requisito**: Ter o Python 3 instalado na máquina.
2. **Baixar o repositório**:
```bash
git clone https://github.com/MS-prog-964/Sistema_Hospitalar.git

📞 Contato
 
Desenvolvido por MS-prog-964

🌐 GitHub: https://github.com/MS-prog-964
 
💡 Projeto desenvolvido com fins educacionais e práticos, simulando fluxos reais de gestão hospitalar.
