# MedTrack

**Acompanhamento de tratamentos com medicamentos: lembrete na hora de cada dose, registro do que foi tomado, histórico de adesão, leitura de receitas com inteligência artificial e compartilhamento com profissionais de saúde.**

Projeto Integrador · app Android/web em Flutter · API em Python (Flask) · MySQL · Docker · Microsoft Azure

---

## O problema

Pacientes com tratamentos longos, principalmente idosos e pessoas com doenças crônicas, costumam tomar vários remédios em horários diferentes. Esquecem doses, não sabem o que já tomaram, e o profissional de saúde só descobre na próxima consulta. Segundo a Organização Mundial da Saúde, só cerca de metade dos pacientes com doenças crônicas segue o tratamento como foi prescrito.

## A solução

O MedTrack organiza o tratamento e acompanha o paciente no dia a dia:

| Necessidade | Como o MedTrack atende |
|---|---|
| Não esquecer doses | Lembrete no horário de cada dose, mesmo com o app fechado, com os botões **✓ Tomei** e **✕ Não tomei** na própria notificação |
| Saber o que já tomou | Início com a próxima dose, as doses do dia e a adesão; doses atrasadas em vermelho |
| Acompanhar a evolução | Histórico por mês e contagem de doses tomadas e perdidas por tratamento |
| Envolver o profissional | Compartilhamento por código, com aprovação do paciente; o profissional só visualiza |
| Cadastrar sem digitar | **MIA**: fotografa a receita, a IA lê e preenche o formulário para o paciente revisar |

## Funcionalidades

- **Contas de paciente e de profissional de saúde.** O cadastro é confirmado por um código de 6 dígitos enviado por e-mail. Há recuperação de senha por código.
- **Tratamentos** cadastrados em 3 etapas: medicamento, frequência e duração.
  - Frequências: diário, dias da semana, a cada X horas e a cada X dias.
  - Duração em dias ou uso contínuo.
  - Ações no tratamento: pausar, retomar, concluir, cancelar e editar.
- **Doses** geradas automaticamente pelo servidor a partir da frequência, com registro de "tomei / não tomei" no Início, no Histórico ou direto na notificação.
- **Histórico** com filtro por mês e doses agrupadas por dia.
- **MIA (leitura de receita):**
  1. Foto pela câmera do app (com lanterna) ou arquivo JPG, PNG ou PDF.
  2. O texto é extraído pelo Azure AI Document Intelligence.
  3. O Google Gemini organiza os medicamentos.
  4. O paciente revisa cada um antes de salvar.
- **Lembretes no celular:** aviso no horário (com os botões) e aviso opcional 5, 15 ou 30 minutos antes. Funcionam offline e depois de religar o aparelho.
- **Compartilhamento:**
  1. O paciente gera um código.
  2. O profissional usa o código.
  3. O paciente aprova.
  4. O profissional acompanha o tratamento em modo só leitura.

  O paciente pode tirar o acesso a qualquer momento.
- **Perfil:** foto (com recorte no círculo), editar nome, alterar senha, notificações, termos de uso, privacidade e excluir conta (com confirmação por senha).

## Arquitetura

![Diagrama de implantação do MedTrack](docs/diagrama-implantacao.png)

- **App (cliente):** Flutter, no celular Android e no navegador. Conversa com o servidor só por HTTPS e guarda o login no armazenamento seguro do aparelho.
- **Servidor:** API Flask, rotina automática (scheduler) e proxy HTTPS (Caddy) em contêineres Docker, numa máquina virtual da Azure. O banco é o MySQL gerenciado da Azure.
- **Serviços de nuvem:**
  - Azure AI Document Intelligence: leitura do texto da receita;
  - Google Gemini: organização dos medicamentos;
  - Gmail: envio dos códigos por e-mail;
  - DuckDNS: nome do servidor;
  - GitHub: código-fonte.

> A hospedagem na Azure está em implantação. Todo o backend já roda em Docker, e é esse mesmo pacote que vai para a nuvem.

## Tecnologias

| Parte | Tecnologias |
|---|---|
| App | Flutter 3.47 / Dart 3.13 · `provider` (estado) · `go_router` (navegação) · `http` · `flutter_secure_storage` (login) · `camera`, `image_picker`, `file_picker` · `flutter_local_notifications` (lembretes) |
| API | Python 3.12 · Flask 3.1 · PyMySQL · bcrypt (senhas) · PyJWT (login) · Flask-Mail · Pillow (fotos) |
| IA | Azure AI Document Intelligence (`prebuilt-read`) · Google Gemini (`google-genai`) |
| Banco | MySQL 8 (10 tabelas relacionais) |
| Infraestrutura | Docker / Docker Compose · Microsoft Azure · Caddy (HTTPS automático) · DuckDNS |

## Estrutura do repositório

```
MedTrack/
├── frontend/              App Flutter
│   ├── lib/app/           rotas e menu (abas do paciente e do profissional)
│   ├── lib/core/          cliente da API, formatos, armazenamento do login
│   ├── lib/features/      uma pasta por funcionalidade: auth, home, tratamentos,
│   │                      doses, historico, mia, lembretes, compartilhamento, perfil
│   └── test/              testes automatizados do app
├── backend/               API Flask
│   ├── routes/            usuario, perfil, tratamento, compartilhamento
│   ├── services/          leitura de receita (OCR + IA)
│   ├── config/            banco de dados e e-mail
│   └── renovar_doses_continuas.py   rotina do scheduler
├── database/medtrack.sql  criação das tabelas
├── docker-compose.yml     API + scheduler + MySQL
└── docs/                  diagrama de implantação
```

## Banco de dados

| Tabela | Guarda |
|---|---|
| `usuarios` | nome, e-mail e senha (hash bcrypt) |
| `profissionais` | profissão, registro e UF (ligado 1 para 1 ao usuário) |
| `tratamentos` | medicamento, dosagem, forma de consumo, início, duração e status |
| `regras_frequencia` · `horarios_frequencia` · `dias_semana_frequencia` | como e quando o remédio é tomado |
| `doses` | cada dose agendada, com status (pendente, tomada ou não tomada) |
| `compartilhamentos` | acesso de um profissional a um tratamento (o código é guardado só como hash) |
| `confirmacoes_cadastro` · `recuperacoes_senha` | códigos por e-mail (hash, validade e limite de tentativas) |

## Como rodar localmente

### Backend (API, scheduler e banco)
Pré-requisito: [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado e aberto. Não é preciso instalar Python nem MySQL.

1. Na pasta `backend/`, copie `.env.example` para `.env` e preencha as chaves: `JWT_SECRET` (obrigatória), Gmail, Azure e Gemini. Para gerar um `JWT_SECRET`:
   ```bash
   python -c "import secrets; print(secrets.token_hex(32))"
   ```
2. Na raiz do projeto:
   ```bash
   docker compose up -d --build
   ```
3. Acesse `http://localhost:5000`. A resposta deve ser "Conexão com o banco de dados estabelecida com sucesso!".

| Comando | O que faz |
|---|---|
| `docker compose up -d` | Liga a API, o scheduler e o banco |
| `docker compose down` | Desliga tudo (os dados do banco são mantidos) |
| `docker compose logs -f api` | Mostra o log da API |
| `docker compose up -d --build` | Liga reconstruindo a API e o scheduler (depois de mudar o código ou o `requirements.txt`) |
| `docker compose down -v` | Desliga e **apaga o banco**, para recriar do zero a partir de `database/` |

**Banco de dados local:**
- Os arquivos `.sql` de `database/` só rodam **na primeira vez** que o banco é criado. Depois de alterar a estrutura, rode `docker compose down -v` e suba de novo (os dados de teste são apagados).
- Para abrir o banco num cliente como o MySQL Workbench, use host `127.0.0.1`, porta `3307`, usuário `medtrack` e senha `medtrack`. Essas credenciais são só do ambiente local de desenvolvimento.
- Para rodar a API pelo Python (`python app.py`, fora do Docker) usando esse banco:
  - coloque no `backend/.env`: `DB_HOST=127.0.0.1`, `DB_PORT=3307`, `DB_USER=medtrack` e `DB_PASSWORD=medtrack`;
  - antes, pare o container da API com `docker compose stop api`, porque os dois usam a porta 5000.

**Tratamentos contínuos:** um tratamento sem `duracao_dias` (campo `null` ou omitido) não tem data de fim. O backend mantém uma janela de 30 dias de doses futuras, e o serviço `scheduler` a repõe a cada seis horas. Ao pausar ou cancelar o tratamento, não são geradas novas doses.

### App
Pré-requisito: Flutter 3.47 ou mais novo.

```bash
cd frontend
flutter pub get
flutter run -d chrome            # navegador: usa http://localhost:5000
flutter run -d emulator-5554     # emulador Android: usa http://10.0.2.2:5000
```

Para apontar para outro servidor (celular físico ou nuvem):

```bash
flutter run --dart-define=API_URL=https://endereco-do-servidor
flutter build apk --dart-define=API_URL=https://endereco-do-servidor
```

### Testes do app
```bash
cd frontend
flutter analyze
flutter test        # 215 testes automatizados
```

## Segurança

- Comunicação com o servidor somente por HTTPS.
- Senhas guardadas com hash bcrypt.
- Acesso às rotas com token JWT, que tem validade.
- Códigos de e-mail e de compartilhamento guardados como hash, com validade.
- Chaves de IA, de e-mail e do banco ficam apenas no `.env` do servidor, nunca no repositório nem no app.
- O profissional só vê um tratamento com aprovação do paciente.
- Excluir a conta apaga todos os dados do usuário.

## Integrantes

| Nome | Responsabilidade |
|---|---|
| Marcelo Amaral | App (Flutter): telas, navegação, lembretes, MIA no app, compartilhamento e testes |
| Antonio Cesar| Backend (Flask): API, banco de dados, geração de doses, integração com IA e e-mails |
