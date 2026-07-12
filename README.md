# IntegraPsisMobile

Aplicativo mobile para gerenciamento de clínicas de psicologia. Desenvolvido em React Native com Expo, o app oferece funcionalidades completas para pacientes, psicólogos e administradores.

**Disponível na Play Store:** [IntegraPsis App](https://play.google.com/store/apps/details?id=com.integrapsis.app&pcampaignid=web_share)

## Sobre o Aplicativo

IntegraPsisMobile é a extensão mobile da plataforma IntegraPsis, trazendo todas as funcionalidades essenciais para a palma da mão:

**Para Pacientes:**
- Visualizar agenda de sessões
- Solicitar novas consultas
- Registrar evolução e humor (mood diary)
- Acessar documentos e histórico

**Para Psicólogos:**
- Gerenciar pacientes e agendas
- Preencher prontuários e anotações clínicas
- Marcar disponibilidade (deixar folgas)
- Confirmar/cancelar sessões

**Para Administradores/Secretária:**
- Dashboard com estatísticas (total de pacientes, agendas, sessões concluídas)
- Gerenciar lista de espera
- Aprovar/negar solicitações de consulta e folga dos psicólogos
- Gerenciar usuários e permissões

## Screenshots

**Tela de Pacientes**
Listagem com filtros por status e pagamento, mostrando estatísticas de ativos, inativos e convênio.

**Tela de Agenda**
Calendário visual com filtros por tipo de sessão e unidade, exibindo agendamentos do dia com opções de confirmar/cancelar.

**Prontuário Eletrônico**
Formulário estruturado com ferramentas de IA (assistente, gravador de voz, câmera), campos para queixas principais, notas e objetivos terapêuticos.

**Dashboard Home**
Visão geral com KPIs (total de pacientes, agendas, sessões concluídas, canceladas) e próximas sessões com ações rápidas.

## Stack Técnico

| Camada | Tecnologias |
|---|---|
| Framework | Expo SDK 54, Expo Router (file-based routing) |
| Linguagem | React Native (v0.81.5), TypeScript |
| Estado | Zustand (auth), React Query (server state) |
| UI | React Native components + customizados |
| Teste | Jest, React Native Testing Library |
| Build | EAS (Expo Application Services) |
| Qualidade | ESLint (strict), TypeScript strict mode |

### Dependências Principais
- **@tanstack/react-query** — cache e sincronização de dados do servidor
- **expo-router** — navegação file-based
- **zustand** — estado global (autenticação)
- **react-native-calendars** — componente de calendário
- **expo-local-authentication** — autenticação biométrica
- **expo-notifications** — notificações push
- **axios** — requisições HTTP

## Arquitetura

```
src/
├── app/              # Rotas (Expo Router) - file-based
│   ├── (auth)/      # Fluxo de login
│   ├── (patient)/   # Telas do paciente
│   ├── (psychologist)/ # Telas do psicólogo
│   └── (secretary)/ # Telas do admin/secretária
├── components/       # Componentes reutilizáveis
├── services/         # Chamadas de API
├── stores/           # Estado global (Zustand)
├── theme/            # Sistema de temas (dark mode)
├── types/            # Interfaces TypeScript
└── utils/            # Funções auxiliares
```

O app é multi-tenant, seguindo a mesma arquitetura do backend (IntegraPsis web) para garantir paridade de funcionalidades.

## Funcionalidades

✅ Autenticação (login, logout, biometria)
✅ Dashboard por role (paciente, psicólogo, admin)
✅ Agendamentos (criar, editar, cancelar)
✅ Gerenciamento de pacientes
✅ Prontuário eletrônico com campos clínicos
✅ Solicitações de consulta
✅ Solicitações de folga (psicólogos)
✅ Lista de espera
✅ Notificações push
✅ Dark mode
✅ Calendário interativo
✅ Ferramentas de IA (assistente, gravador, câmera)


## Minha Atuação

Desenvolvi e mantenho o aplicativo mobile, contribuindo em:

- Arquitetura e setup inicial com Expo Router
- Desenvolvimento de telas (patient, psychologist, secretary)
- Integração com APIs do backend via React Query
- Sistema de autenticação (login, biometria, JWT)
- Gerenciamento de estado (Zustand + React Query)
- Temas e dark mode
- Componentes reutilizáveis
- Build e deployment via EAS
- Testes com Jest

## Sobre o Projeto

Desenvolvido pela **IntegraTech** como parte da plataforma IntegraPsis para gestão de clínicas de psicologia. O app foi publicado na Play Store e está em uso por pacientes, psicólogos e administradores de clínicas.

Este repositório documenta a arquitetura, stack técnico e funcionalidades do aplicativo mobile, servindo como portfólio técnico do desenvolvimento.

## Contato

Rafael Lima de Matos
- Email: rafaellima151204@gmail.com
- LinkedIn: linkedin.com/in/rafael-lima-matos
- GitHub: github.com/rafaelmatos1512
