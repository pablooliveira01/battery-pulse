<div align="center">
  <img src="docs/assets/banner.svg" alt="Battery Pulse — Motor Local-First de Telemetria de Bateria para Zepp OS 3.0+" width="100%" />
  <br /><br />
  <img src="docs/assets/icon.png" alt="Ícone do Battery Pulse" width="88" height="88" />
  <h1>Battery Pulse</h1>
  <p><strong>Motor local-first de telemetria de bateria para smartwatches Zepp OS 3.0+.</strong></p>

  <p>
    <a href="README.md">English</a> &nbsp;|&nbsp; <strong>Português (Brasil)</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Zepp%20OS-3.0%2B-00d8ff?style=flat-square" alt="Zepp OS 3.0+" />
    <img src="https://img.shields.io/badge/Arquitetura-Local--First-10b981?style=flat-square" alt="Local-First" />
    <img src="https://img.shields.io/badge/Nuvem-Zero%20Cloud-6366f1?style=flat-square" alt="Zero Cloud" />
    <img src="https://img.shields.io/badge/Idiomas-22%20Idiomas-0284c7?style=flat-square" alt="22 Idiomas" />
    <img src="https://img.shields.io/badge/Vers%C3%A3o-v1.0.0-0f172a?style=flat-square" alt="v1.0.0" />
  </p>
</div>

O **Battery Pulse** transforma seu smartwatch Amazfit em um instrumento de precisão para telemetria de bateria — registrando cada variação de carga em segundo plano com impacto mínimo, sincronizando lotes offline com o celular em janelas agendadas e renderizando análises vetoriais diretamente no Zepp App, com **zero contas, zero anúncios e zero nuvem**.

---

## Vitrine da Interface no Relógio (Redondo & Quadrado)

Layouts adaptativos desenvolvidos especificamente para **33 modelos Amazfit** em **8 resoluções circulares e quadradas/retangulares**:

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="docs/assets/pt-br/round-tab1.png" alt="Relógio Redondo — Tab 1: Anel de Bateria, Gráfico 7D e Autonomia" width="190" /><br />
        <sub><strong>Redondo · Tab 1</strong><br />Anel, Rampas de Carga 7D e Autonomia</sub>
      </td>
      <td align="center">
        <img src="docs/assets/pt-br/round-tab2.png" alt="Relógio Redondo — Tab 2: Sono vs Dia e Últimos Ciclos" width="190" /><br />
        <sub><strong>Redondo · Tab 2</strong><br />Sono vs. Dia, Ciclos Segmentados e Sync</sub>
      </td>
      <td align="center">
        <img src="docs/assets/pt-br/square-tab1.png" alt="Relógio Quadrado — Tab 1: Tendência 24H e Taxa de Dreno" width="190" /><br />
        <sub><strong>Quadrado · Tab 1</strong><br />Visual Limpo, Tendência 24H e Dreno</sub>
      </td>
      <td align="center">
        <img src="docs/assets/pt-br/square-tab2.png" alt="Relógio Quadrado — Tab 2: Detalhes, Ciclos e Dock de Sync" width="190" /><br />
        <sub><strong>Quadrado · Tab 2</strong><br />Ciclos Centralizados e Sync In-Place</sub>
      </td>
    </tr>
  </table>
</div>

---

## Destaques Técnicos

### 1. Motor Resiliente em Segundo Plano no Relógio
- **Coleta em Múltiplas Camadas:** Combina monitoramento instantâneo de variações de bateria com um heartbeat leve de 10 minutos e uma sonda passiva independente de 30 minutos, preservando leituras mesmo após suspensões do sistema ou treinos pesados.
- **Fila Offline e Sincronização BLE Agendada:** Quando o Bluetooth está desconectado, as amostras ficam seguras na memória local do relógio e são enviadas automaticamente em lotes nas janelas **Balanceado (`5x/dia`)** ou **Econômico (`3x/dia`)** — com retentativas limitadas e sem exigir intervenção manual.
- **Alerta Vibratório Inteligente de Bateria Baixa:** Vibração única e discreta no pulso ao atingir o limiar escolhido (**`15%`**, **`20%`** ou **`25%`**), funcionando mesmo com a tela apagada ou em Always-On Display (AOD). Respeita automaticamente o horário noturno silencioso (`21:51–08:00`) e só rearma após recarga (histerese de `+5%`).
- **Feedback Visual In-Place no Relógio:** Tocar em **`SINCRONIZAR`** na Tab 2 anima a linha do dock e o aro perimetral na própria tela (`ciano` enviando → `verde` concluído / `âmbar` na fila / `vermelho` erro), mantendo o HUD de tela cheia dedicado exclusivamente aos alarmes automáticos.

### 2. Painel em 3 Abas no Zepp App e 8 Gráficos SVG Animados
No Zepp App, toda a experiência é organizada em três abas limpas — **Painel**, **Ajustes** e **Diagnóstico**:
- **8 Gráficos Vetoriais SVG com Animações Declarativas Sutis** (nítidos no Android WebView e iOS WKWebView, respeitando `prefers-reduced-motion`):
  1. **Medidor Radial Principal (Hero Gauge)** — Preenchimento do arco sincronizado com o marcador luminoso da ponta e painel lateral 2×2 integrado.
  2. **Régua "Quando Carregar?"** — Linha do tempo horizontal ligando `Agora (%)` → marco ideal de recarga/alerta (data e hora estimadas) → `0%`.
  3. **Curva de Bateria (`24H | 48H | 7D | Ciclo`)** — Varredura linear única da esquerda para a direita, áreas em degradê de descarga e recarga, linha tracejada do alerta, raios nos picos de carga e projeção futura tracejada.
  4. **Perfil de Dreno 24h (Circadiano)** — Mapa de intensidade hora a hora (`00h–23h`) com faixa noturna, pico em `%/h` e comparativo Pico vs. Hora Mais Econômica.
  5. **Consumo Diário 7 Dias** — Barras com degradê vertical, ícones de recarga, linha de média semanal anticolisão e **exclusão automática do dia atual incompleto** da média e de Melhor/Pior Dia.
  6. **Dia vs. Noite (Split)** — Barra proporcional com ícones sol/lua e destaque automático de consumo (ex.: `Dia consome 3.9× mais que o sono`).
  7. **Eficiência de Ciclos** — Trilhos vetoriais arredondados comparando cada ciclo fechado frente à sua média histórica.
  8. **Saúde do Pipeline & Sparkline `TRACE BG`** — Fluxo vertical em 3 cards largos (`Serviço em 2º plano` → `Sonda 30m & Fila offline` → `Sincronização & App`) com setas animadas quando ativo e legenda humana (`Queda · Rotina · Sonda · Parado`).
- **3 Temas Visuais e 22 Idiomas:** Alternância instantânea entre **Cyber Dark**, **AMOLED Puro** e **Claro Limpo**, além de seletor customizado para todos os **22 idiomas oficiais do Zepp OS**.
- **Ferramentas Avançadas Locais:** Exportação síncrona copiável em **JSON / CSV**, **Prompt de Diagnóstico para IA** sanitizado (zero segredos), limpeza de histórico com confirmação em 2 toques, teste de alarme em 30s e **Webhook HTTPS opcional** (desligado por padrão).

### 3. Privacidade por Design
- **100% Local-First:** Todas as leituras do relógio e até 60 dias (1.500 leituras) de histórico no celular permanecem exclusivamente nos seus dispositivos.
- **Sem Conta, Sem Anúncios, Sem Telemetria Oculta:** Zero servidores do desenvolvedor, zero SDKs de rastreamento e zero acesso a dados biométricos ou de saúde.
- **Cada Permissão Justificada:** Auditoria completa das permissões em [`PRIVACY.md`](PRIVACY.md).

---

## Links Rápidos e Suporte

| Recurso | Descrição |
| --- | --- |
| [Visão de Arquitetura](docs/ARCHITECTURE.md) | Pipeline em 4 camadas, resiliência offline e engenharia analítica |
| [Guia de Webhooks e Automações](docs/WEBHOOKS.md) | Contrato JSON HTTP real + receitas para Home Assistant, n8n e Grafana/InfluxDB |
| [Compatibilidade de Modelos e Idiomas](docs/COMPATIBILITY.md) | Matriz completa dos 33 modelos Amazfit (8 targets) e 22 idiomas |
| [Perguntas Frequentes (FAQ)](docs/FAQ.md) | Permissões Android/iOS, sync 5x vs. 3x, calibração, exportação JSON/CSV e prompt IA |
| [Política de Privacidade](PRIVACY.md) | Detalhamento de permissões e garantias local-first |
| [Histórico de Versões](CHANGELOG.md) | Registro oficial de mudanças a partir da `v1.0.0` |
| [Política de Segurança](SECURITY.md) | Canal responsável para reporte de falhas de segurança ou privacidade |

### Formulários de Suporte da Comunidade
- [Reportar um Bug](.github/ISSUE_TEMPLATE/bug_report.yml) — Informe modelo do relógio, versão do sistema e resumo do Diagnóstico
- [Sugerir Correção de Tradução](.github/ISSUE_TEMPLATE/translation_fix.yml) — Ajude a aprimorar qualquer um dos 22 idiomas
- [Pedir Recurso ou Integração](.github/ISSUE_TEMPLATE/feature_request.yml) — Sugira novas métricas ou receitas de Webhook

---

<div align="center">
  <sub>
    <strong>Battery Pulse</strong> — Todos os direitos reservados (All Rights Reserved).<br />
    O código-fonte do aplicativo é proprietário e fechado. Este repositório público centraliza a documentação oficial, transparência de privacidade, integrações por webhook e suporte da comunidade.
  </sub>
</div>
