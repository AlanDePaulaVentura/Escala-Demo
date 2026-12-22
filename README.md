# 📅 FarmaSync — Escala Interativa (Modelo 5x2)

Aplicação web interativa desenvolvida para organizar, projetar e gerenciar escalas de trabalho no modelo **5x2** em operações de varejo farmacêutico — combinando consulta simples para a equipe no dia a dia com um painel administrativo completo para a gestão.

🌐 **Demo ao vivo:** [Acessar FarmaSync Demo](https://alandepaulaventura.github.io/Escala-Demo/)

---

## 🎯 Contexto e Problema Resolvido

A adaptação para a **escala 5x2** trouxe um desafio operacional complexo para o varejo: garantir duas folgas semanais para toda a equipe sem deixar nenhum turno descoberto ou gerar gargalos no atendimento.

1. **Etapa 1 — Modelagem da escala:** primeiro foi desenhada e validada uma matriz base de **21 semanas** equilibrando turnos (manhã e tarde), sábados intercalados entre farmacêuticas, domingos de plantão e distribuição justa de folgas sem furos de cobertura.
2. **Etapa 2 — Aplicação web:** com a escala validada, acompanhar mudanças, feriados, férias e trocas de folga em planilhas estáticas continuava trabalhoso para a gestão e pouco prático para consulta dos colaboradores. O **FarmaSync** nasceu para transformar essa rotina em um sistema interativo acessível pelo navegador.

---

## ✨ Funcionalidades

### 👥 Visão da Equipe (Acesso Livre)
* **Calendário Mensal Interativo:** visualização clara de turnos, folgas da semana, domingos de plantão, feriados (abertos ou fechados), férias e horas extras.
* **Resumo pronto para WhatsApp:** cópia formatada da escala do **dia** ou da **semana inteira (Seg–Dom)** em um clique.
* **Impressão de Calendário Anual (A4):** grade de 12 meses com legenda visual e rodapé resumindo todos os **plantões**, **feriados** e **férias** do ano.
* **Modo Claro / Escuro:** alternância de tema com preferência salva no navegador.

### 🛠️ Painel Administrativo (Protegido por Login)
* **Projeção Contínua (Ciclo de 84 Semanas):** parte da matriz base validada (`BASE_CYCLE_21`) e projeta automaticamente as semanas seguintes (`buildCycle84`), alternando turnos e sábados e aplicando validação de conflitos (`isDoubleOffConflict`) para evitar duas folgas simultâneas no mesmo turno.
* **Ciclo de Plantão Configurável:** permite ajustar a frequência (2/2, 3/3, 4/4, 5/5, 6/6 semanas ou desativado) e reveza automaticamente **Equipe 1** e **Equipe 2** entre Manhã e Tarde nos domingos de plantão.
* **Feriados Fixos e Móveis:** calcula automaticamente datas móveis (Carnaval, Paixão de Cristo e Corpus Christi via algoritmo gregoriano da Páscoa) e permite definir se a unidade abre ou fecha, mantendo a regra legal das folgas semanais.
* **Trocas de Folga na Semana:** alteração pontual de folgas com alerta automático caso outro colaborador já esteja de folga no dia escolhido.
* **Gestão de Férias:** opções pré-definidas (12+12, 12+18, 7+23, **Vende tudo** ou períodos personalizados), aviso de sobreposição de datas e exportação de relatório em `.txt`.
* **Horas Extras e Dias Trabalhados:** registro de horas extras (inclusive apoio de colaboradores de outras unidades) e controle de compensação (receber ou folgar).
* **Customização da Equipe:** inverter horários entre colaboradores, inverter turno individual (Manhã ↔ Tarde), renomear, definir horário fixo e adicionar/remover integrantes.
* **Relatórios e Exportação:**
  * **Relatório Geral do Mês** (prévia com indicadores, cópia para WhatsApp, download `.txt` e impressão/PDF).
  * **Exportação para Excel (`.xlsx`)** estilizado com cores por status (`xlsx-js-style`).
  * **Backup e Restauração (`.json`)** de todas as configurações.

---

## 🏗️ Arquitetura e Tecnologias

* **Front-end:** HTML5, CSS3 (Grid, Flexbox, CSS Variables, `@media print`) e JavaScript (Vanilla ES6+), sem necessidade de build step.
* **Exportação de Planilhas:** [`xlsx-js-style`](https://github.com/gitbrent/xlsx-js-style) para geração client-side de arquivos `.xlsx` formatados.
* **Produção vs. Versão Demo:**
  * **Em produção:** autenticação via **Firebase Authentication** (persistência por sessão) e sincronização em tempo real entre dispositivos via **Cloud Firestore** (`onSnapshot`).
  * **Nesta versão Demo (Portfólio):** todas as credenciais e dados reais foram removidos em conformidade com a **LGPD**. O sistema carrega uma massa de dados fictícios e salva as alterações localmente via `localStorage`.

---

## 🚀 Como Testar a Versão Demo

1. Acesse o link da Demo no GitHub Pages (ou abra o arquivo `index.html` diretamente no navegador).
2. Navegue livremente pelo calendário como **membro da equipe**.
3. Para testar o **painel administrativo**, clique em **🔓 Testar como Admin** no banner superior ou em **🔒 Admin** usando as credenciais fictícias já preenchidas:
   * **E-mail:** `admin@farmasync.demo`
   * **Senha:** `demo1234`
4. Para desfazer seus testes e voltar aos exemplos iniciais, utilize o botão **🔄 Resetar Demo** no rodapé administrativo.

---

## 🔒 Privacidade e LGPD

Esta versão pública utiliza marca fictícia (**FarmaSync — Unidade Demo**), nomes ilustrativos e dados de exemplo exclusivamente para fins de demonstração técnica em portfólio. Nenhuma informação real de empresas, unidades ou colaboradores está presente neste repositório.
