<div align="center">

<img src="akron/docs/identidade/akron-logo-completa.png" alt="Logo do Ákron" width="140">

# Ákron — Monitoramento Ambiental de Estoques e Ambientes de Produção

**Do sensor ao alerta:** ESP32 → API REST em PHP → MySQL → painel web com alertas, relatórios e controle de acesso.

![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-IoT-E7352C?logo=espressif&logoColor=white)
![Playwright](https://img.shields.io/badge/Testes-Playwright-2EAD33?logo=playwright&logoColor=white)
![Scrum](https://img.shields.io/badge/Gestão-Scrum%20%2B%20Kanban-0A66C2)

*TCC do curso Técnico em Desenvolvimento de Sistemas — SENAI São João da Boa Vista (Mococa/SP, 2026)*
*Desenvolvido pela equipe **Athenas Desenvolvimento de Sistemas***

</div>

---

## Resumo 

Muitas indústrias controlam estoque e produção, mas não acompanham de forma contínua as condições físicas do ambiente (temperatura, umidade, qualidade do ar, radiação UV). O **Ákron** resolve isso de ponta a ponta:

1. um **ESP32** lê os sensores e envia as medições por HTTPS/JSON;
2. uma **API REST em PHP** valida, classifica cada leitura (normal / atenção / crítico) e grava no **MySQL**;
3. o sistema **gera alertas sem duplicá-los** e acompanha cada um até a resolução;
4. gestores acompanham tudo em um **painel web responsivo** (tema claro/escuro), com gráficos atualizados a cada 15 segundos e **relatórios em CSV e PDF**;
5. o acesso é controlado **por perfil e por estoque**, com auditoria das ações administrativas.

## Veja funcionando

- 🌐 **Site da Athenas e do projeto:** https://athenas.dev.br/
- ▶️ **Apresentação do Ákron:** https://athenas.dev.br/apresentacao.html
- 🎬 **Vídeo de 1 min 46 s (do sensor ao painel e ao app):** https://athenas.dev.br/media/apresentacao-akron.mp4

<details>
<summary><b>🇺🇸 English summary</b></summary>

**Ákron** is an environmental monitoring system for warehouses and production areas. An ESP32 reads temperature, humidity, air-quality and UV sensors and posts the readings as JSON to a PHP REST API backed by MySQL. The back-end classifies every reading against per-sensor limits, opens de-duplicated alerts with a full lifecycle (pending → acknowledged → normalized → resolved), enforces role- and warehouse-based access control, and exports full CSV/PDF reports. A responsive web dashboard (Chart.js) refreshes every 15 s. The project was built by a 5-person team using Scrum; my roles were **Back-end Developer and Scrum Master**. Backed by 300+ automated checks (API, UI with Playwright, migrations, reports).

</details>

---

## Meu papel no projeto

Equipe de 5 pessoas, desenvolvimento com Scrum. **Eu atuei como Desenvolvedora Back-end e Scrum Master.**

**Como Desenvolvedora Back-end**
- Implementação da lógica interna da aplicação e do **processamento das leituras enviadas pelos sensores IoT**.
- Integração da aplicação com o banco de dados via **PDO e consultas preparadas**.
- Regras de negócio da API: validação de leituras, classificação por limites configuráveis, geração e **deduplicação de alertas**, autenticação e permissões por estoque.

**Como Scrum Master**
- Acompanhei o andamento das **10 sprints** do projeto (mais as sprints intermediárias "X.5", dedicadas a testes e correções) e a organização das etapas.
- Organizei o fluxo de trabalho no **quadro Kanban físico** (pendente → em andamento → concluído).
- Removi impedimentos e mantive a comunicação entre PO, desenvolvimento, banco de dados, front-end e documentação.

> Os demais papéis foram: **Anna Hilda** (Product Owner e Full Stack), **Carlos Eduardo** (Front-end), **Marcelo Duzzi** (Banco de Dados) e **Beatriz Gonçalves** (Documentação).

---

## O que este projeto demonstra

| Competência | Onde está no projeto |
|---|---|
| Desenho de **API REST** com autenticação | Login com token `Bearer`, chave de sensor via `X-Chave-Sensor`, códigos HTTP corretos (401/403/405/422) — [`akron/docs/API.md`](akron/docs/API.md) |
| **Segurança no back-end** | Senhas com `bcrypt`, PDO com prepared statements, token CSRF, saída escapada contra XSS, cookie `HttpOnly` + `SameSite=Lax`, bloqueio após 5 logins falhos em 15 min, sessão de 2 h invalidada se o IP mudar |
| **Modelagem relacional** e migrações | 9 tabelas com chaves estrangeiras (InnoDB, `utf8mb4`), migração versionada **idempotente** que preserva dados existentes |
| **Regras de negócio** não triviais | Alerta sem duplicação, severidade que escala, normalização automática, detecção de lacunas de comunicação, proteção do último administrador |
| **Integração hardware ↔ software (IoT)** | Firmware do ESP32 com Wi-Fi, NTP e HTTPS com validação de certificado |
| **Testes automatizados** | API, interface (Playwright em 3 tamanhos de tela × 2 temas), migração, relatórios, atualização em tempo real |
| **Metodologias ágeis** | Scrum + Kanban, 10 sprints, papéis definidos, sprints de teste |
| **Documentação** | Requisitos rastreáveis (RF01–RF18), casos de uso, MER/DER, 94 páginas de TCC |

---

## Funcionalidades

- **Estoques e sensores:** cadastro, edição e desativação (histórico sempre preservado, inclusive em transferências); quatro limites configuráveis por sensor (atenção/crítico, mín./máx.) e prazo de comunicação.
- **Monitoramento:** temperatura, umidade, qualidade do ar, ruído, pressão e UV, com gráficos por unidade e atualização automática a cada 15 s (com aviso de falha de conexão e recuperação automática).
- **Alertas:** gerados por leitura, sem duplicação enquanto a irregularidade continua, com ciclo de vida completo e observações na resolução.
- **Relatórios:** filtros por estoque, sensor, tipo, período e valor; estatísticas; **CSV e PDF com todos os registros do filtro** (o PDF é gerado pelo próprio servidor, sem biblioteca externa).
- **Usuários e permissões:** perfis administrador/usuário e acesso **por estoque**, aplicado nas páginas, nas consultas e na API.
- **Minha conta:** nome, senha, foto e tema (claro/escuro/automático) por usuário.
- **Auditoria:** ações administrativas registradas com autor, descrição e horário.
- **Dados de demonstração** marcados e separados dos reais (`php sql/demonstracao.php instalar | remover`).

---

## Arquitetura

```mermaid
flowchart LR
    S["Sensores<br/>DHT11 · GUVA-S12SD · MQ135"] --> E["ESP32<br/>Wi-Fi + HTTPS"]
    E -- "POST JSON<br/>X-Chave-Sensor" --> A["API REST<br/>PHP 8.x"]
    A --> C["Controllers<br/>regras de negócio"]
    C --> M["Models + PDO<br/>prepared statements"]
    M --> D[("MySQL / MariaDB")]
    A --> W["Painel web<br/>HTML · CSS · JS · Chart.js"]
    A --> P["App móvel<br/>token Bearer"]
```

A aplicação é dividida em camadas (rotas → controllers → models/serviços → banco), de modo que web e API **compartilham as mesmas regras de negócio**.

### Ciclo de vida de um alerta

```mermaid
stateDiagram-v2
    [*] --> Pendente: leitura fora dos limites
    Pendente --> Reconhecido: administrador reconhece
    Pendente --> Normalizado: valor volta ao normal
    Reconhecido --> Normalizado: valor volta ao normal
    Pendente --> Resolvido: administrador resolve
    Reconhecido --> Resolvido: administrador resolve
    Normalizado --> Resolvido: administrador resolve
    Resolvido --> [*]
```

Enquanto o valor continua fora da faixa, nenhum alerta novo é criado; se a situação piorar, a severidade registrada sobe.

---

## Stack

| Camada | Tecnologias |
|---|---|
| Hardware / IoT | ESP32 DevKit V1, DHT11 (temperatura/umidade), GUVA-S12SD (UV), MQ135 (qualidade do ar) |
| Back-end | PHP 8.1+, PDO, sessões, JSON/HTTP |
| Banco de dados | MySQL 5.7+ / MariaDB 10.3+ (InnoDB, `utf8mb4`) |
| Front-end | HTML, CSS, JavaScript, Chart.js (local, sem CDN) |
| Qualidade | Python (testes de API), Playwright (testes de interface), scripts PHP (testes unitários) |
| Hospedagem | Apache / cPanel |
| Gestão | Scrum, Kanban |

---

## Exemplo de uso da API

**Enviar uma leitura (o que o ESP32 faz):**

```http
POST /api/leituras.php
Content-Type: application/json
X-Chave-Sensor: <chave configurada no servidor>

{ "sensor_id": 1, "valor": 36.5 }
```

O horário é registrado **pelo servidor**, e o estoque é obtido do cadastro do sensor (nunca confiado ao remetente). Leitura, limites usados, classificação, última comunicação e eventual alerta são gravados **na mesma transação**.

**Autenticar e consultar (app móvel / integrações):**

```http
POST /api/login.php
{ "login": "usuario", "senha": "********" }
→ { "sucesso": true, "token": "...", "usuario": { ... } }

GET /api/dashboard.php?estoque_id=1
Authorization: Bearer <token>
```

Documentação completa dos endpoints: [`akron/docs/API.md`](akron/docs/API.md).

---

## Banco de dados

Tabelas principais: `usuario`, `estoques`, `usuario_estoque` (permissão por estoque), `sensores`, `leitura_sensor`, `alertas`, `auditoria`, `tentativas_login` e `migracoes`.

Cada leitura guarda uma **cópia dos limites vigentes** no momento do registro — alterar um limite depois não reescreve o histórico.

---

## Qualidade: testes automatizados

Executados em PHP 8.3, MariaDB 11.4 e 10.11, Apache 2.4 e Chromium automatizado, sempre com **bancos descartáveis** (nunca dados de produção).

| Verificação | O que cobre | Resultado |
|---|---|---|
| API (`tests/api_test.py`) | Autenticação, permissão por estoque, validação, alertas, exportação, histórico em transferências | **75** verificações aprovadas |
| Conta e relatórios (`revisao_test.py`) | Senha, tema, foto, tipos de sensor, CSV e PDF | **42** aprovadas |
| Interface (`ui_test.cjs`) | Desktop, tablet e celular, temas claro e escuro, erros de JS e rolagem horizontal | **182** aprovadas |
| Atualização automática (`ui_realtime.cjs`) | Ciclo de 15 s, falha e recuperação de conexão | **6** aprovadas |
| Migração do banco | Preservação de dados, segunda execução sem alterações, proteção por admin e CSRF | **18 + 6** aprovadas |
| Unitários | Classificação do estado dos estoques e lacunas de comunicação | 9 cenários |
| Segurança | Bloqueio de login após 5 falhas; pastas internas respondem 403 | Conforme esperado |

Além disso, foram feitos **testes físicos** com o ESP32 e os sensores.

---

## Gestão ágil

- Scrum adotado desde ~maio, com papéis de Product Owner e Scrum Master definidos.
- **10 sprints principais**: proposta e viabilidade → documentação → requisitos → sensores → back-end → banco de dados → plataforma web → aplicativo → site institucional → finalização do TCC.
- **Sprints X.5** reservadas para testes, revisões e correções.
- **Pesquisa de campo** com representantes de empresas (9 respostas): 7 de 9 consideraram que dados de monitoramento ajudariam na tomada de decisão, e os alertas automáticos, gráficos, relatórios e acesso remoto foram as funções mais citadas.

---

## Telas

<table>
  <tr>
    <td align="center"><b>Monitoramento</b><br><img src="akron/docs/capturas-v3/monitoramento-desktop-claro.png" width="380"></td>
    <td align="center"><b>Alertas</b><br><img src="akron/docs/capturas/desktop/06-alertas.png" width="480"></td>
  </tr>
  <tr>
    <td align="center"><b>Estoques</b><br><img src="akron/docs/capturas-v3/estoques-desktop-claro.png" width="380"></td>
    <td align="center"><b>Relatórios (CSV/PDF)</b><br><img src="akron/docs/capturas/desktop/07-relatorio.png" width="480"></td>
  </tr>
</table>

> Todos os dados exibidos são **simulados** (dados de demonstração).

---

## Executar em outro ambiente (opcional)

O sistema está publicado em https://athenas.dev.br/. Para rodar em outra máquina:

<details>
<summary><b>Ver o passo a passo</b></summary>

**Requisitos:** PHP 8.1+ com `pdo_mysql`, `iconv` e `gd`; MySQL 5.7+ ou MariaDB 10.3+.

```bash
# 1. Clone o repositório
git clone https://github.com/bywoliveira/akron-monitoramento-ambiental.git
cd akron-monitoramento-ambiental/akron

# 2. Crie o banco, a estrutura e o administrador inicial (o script já cria o banco_tcc)
mysql -u root -p < sql/schema.sql

# 3. Configure a conexão (este arquivo NÃO vai para o Git)
cp app/config/conexao.local.exemplo.php app/config/conexao.local.php
# edite conexao.local.php com host, banco, usuário e senha

# 4. (Opcional) carregue dados de demonstração
php sql/demonstracao.php instalar

# 5. Suba o servidor de desenvolvimento
php -S 127.0.0.1:8000 router-dev.php
```

Acesse `http://127.0.0.1:8000/`. O administrador inicial é `admin` com a senha `Admin@123` — **troque-a em "Minha conta" no primeiro acesso**. As contas de demonstração usam a senha `Demo@2026`.

Mais detalhes (XAMPP, cPanel, variáveis de ambiente `AKRON_DB_*`, chave dos sensores): [`akron/INSTALACAO.md`](akron/INSTALACAO.md).

### Firmware do ESP32

O sketch está em [`akron_esp32/akron_esp32.ino`](akron_esp32/akron_esp32.ino). Antes de gravar na placa, preencha **seu** Wi-Fi, a URL da sua API e a chave dos sensores (a mesma definida em `chave_sensores` ou `AKRON_CHAVE_SENSORES` no servidor).

</details>

---

## Estrutura do repositório

```text
akron/                 Sistema web + API
├── api/               Endpoints JSON (login, estoques, sensores, leituras, alertas, relatório…)
├── app/
│   ├── config/        Configuração e conexão PDO
│   ├── controllers/   Regras de negócio compartilhadas por web e API
│   ├── models/        Consultas preparadas e escopo por estoque
│   ├── services/      CSV/PDF, migração do banco, histórico
│   └── views/         Páginas e componentes
├── includes/          Sessão, CSRF, permissões e auditoria
├── public/assets/     CSS, JS, fontes e Chart.js locais
├── sql/               Schema, migração e dados de demonstração
├── tests/             Testes de API, interface, migração e unitários
└── docs/              API, validação, limites ambientais e capturas
akron_esp32/           Firmware do ESP32
index.html, css/, js/  Site institucional da Athenas
apresentacao.html      Apresentação do projeto
```

---

## Status, limitações e próximos passos

Transparência sobre o que foi — e o que não foi — validado:

- ✅ Validado em **ambiente simulado e controlado**, com dados de teste e demonstração. **Não foi validado em uma indústria real.**
- ⚠️ Sensores de baixo custo: as leituras de **UV e qualidade do ar (MQ135) ainda dependem de calibração**; o DHT11 não mede abaixo de 0 °C. Eles não substituem instrumentos certificados.
- ⚠️ Os limites ambientais genéricos do código **não são recomendações técnicas** (veja [`akron/docs/LIMITES-AMBIENTAIS.md`](akron/docs/LIMITES-AMBIENTAIS.md)).
- ⚠️ O aplicativo móvel consome esta API, mas **seu código não está neste repositório**.

**Próximos passos planejados:** notificações push/e-mail, uma chave de API por sensor (hoje é única por instalação), HTTPS em todos os ambientes e CORS restrito, validação da faixa física das leituras, política de retenção e arquivamento de dados, novos sensores e análise preditiva.

---

## Equipe — Athenas Desenvolvimento de Sistemas

| Integrante | Papel | GitHub |
|---|---|---|
| **Bianca Moreira de Oliveira** | **Scrum Master e Desenvolvedora Back-end** | [@bywoliveira](https://github.com/bywoliveira) |
| Anna Hilda Castelani Frezarini | Product Owner e Desenvolvedora Full Stack | [@Nananilda](https://github.com/Nananilda) |
| Carlos Eduardo Martins da Costa | Desenvolvedor Front-end | [@Carlos-Eduardo-Costa](https://github.com/Carlos-Eduardo-Costa) |
| Marcelo Duzzi Santonio | Banco de Dados | [@Mar3l00](https://github.com/Mar3l00) |
| Beatriz Gonçalves Lense Campos | Documentação | [@biagoncalvezx](https://github.com/biagoncalvezx) |

**Orientação:** Prof. Leonardo Oliveira Casellato, Prof. Ricardo Akira Harada e Prof. Wellinton Cardoso Teodoro — SENAI São João da Boa Vista.

---

## Documentação

- 📄 **[TCC completo (PDF, 94 páginas)](docs/TCC-Akron.pdf)**
- [API](akron/docs/API.md) · [Validação](akron/docs/VALIDACAO.md) · [Limites ambientais](akron/docs/LIMITES-AMBIENTAIS.md) · [Segurança do servidor](akron/docs/SEGURANCA-SERVIDOR.md) · [Sensores e integração](akron/docs/SENSORES-E-INTEGRACAO.md)

## Licenças de terceiros

Chart.js, Inter e Montserrat mantêm suas licenças originais nos respectivos diretórios em `akron/public/assets`.

---

## Contato

**Bianca Moreira de Oliveira** — Desenvolvedora Back-end | Scrum Master
🔗 [LinkedIn](https://www.linkedin.com/in/bianca-moreira-de-oliveira-013059390/) · 💻 [GitHub](https://github.com/bywoliveira) · 🌐 [Projeto no ar](https://athenas.dev.br/)
