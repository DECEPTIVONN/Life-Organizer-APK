<div align="center">

<img src="https://raw.githubusercontent.com/DECEPTIVONN/Life-Organizer-APK/main/assets/banner.svg" alt="Life Organizer — Android APK" width="100%" />

# Life Organizer — Android APK

**Seu sistema completo de organização pessoal, disciplina e evolução — direto no seu Android.**

[![Última versão](https://img.shields.io/github/v/release/DECEPTIVONN/Life-Organizer-APK?label=vers%C3%A3o&style=for-the-badge&color=f97316)](https://github.com/DECEPTIVONN/Life-Organizer-APK/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/DECEPTIVONN/Life-Organizer-APK/total?label=downloads&style=for-the-badge&color=10b981)](https://github.com/DECEPTIVONN/Life-Organizer-APK/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/DECEPTIVONN/Life-Organizer-APK/android.yml?label=build&style=for-the-badge)](https://github.com/DECEPTIVONN/Life-Organizer-APK/actions/workflows/android.yml)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/DECEPTIVONN/Life-Organizer-APK/releases/latest)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-71717a?style=for-the-badge)](LICENSE)

<br />

<a href="https://github.com/DECEPTIVONN/Life-Organizer-APK/releases/download/android-latest/planner-latest.apk">
  <img src="https://img.shields.io/badge/⬇️%20BAIXAR%20O%20APK%20MAIS%20RECENTE-f97316?style=for-the-badge&labelColor=18181b" alt="Baixar o APK mais recente" height="44" />
</a>

<sub>Última build publicada na release contínua <a href="https://github.com/DECEPTIVONN/Life-Organizer-APK/releases/tag/android-latest"><code>android-latest</code></a></sub>

</div>

---

## ✨ O que é o Life Organizer?

Um planejador de vida completo em um único aplicativo Android. Reúna metas, rotina, hábitos, finanças, estudos, notas e revisões em um painel elegante com gamificação — XP, níveis, ofensiva e ligas — para manter a constância todos os dias.

> 🔒 O código-fonte fica em um repositório privado. **Este repositório público** é o canal oficial de distribuição: contém o workflow de build, a documentação e as releases assinadas do APK.

---

## 📱 Principais recursos

| Módulo | O que faz |
| --- | --- |
| 🎯 **Metas & Visão** | Metas anuais por área da vida, linha do tempo de objetivos e Vision Board personalizável |
| ✅ **Checklist & Missões Diárias** | Tarefas do dia com prioridade, tags, subtarefas, recorrência e recompensas de XP |
| 🔁 **Rotina & Hábitos** | Rotina semanal em grade, hábitos bons e ruins com histórico e acompanhamento de sequência |
| 💰 **Finanças** | Receitas, despesas, orçamento mensal, contas bancárias, cartões, dívidas e planejador de investimentos |
| 📅 **Calendário & Meu Dia** | Agenda, registros diários, gratidão, decretos, oração, água, sono e alimentação |
| 📚 **Anuais & Estudos** | Livros do ano, meta de leitura, leitura bíblica e revisões semanais e mensais |
| 📝 **Notas & Documentos** | Notas com tags e menções, arquivamento de documentos e lembretes com timer/Pomodoro |
| 🏆 **Gamificação** | XP, níveis, ofensiva, conquistas, ligas e classificação |
| ☁️ **Sincronização** | Backup local/offline e sincronização opcional entre dispositivos |
| 🔔 **Notificações nativas** | Alarmes de tarefas, rotina, notas e timers funcionando com o app fechado |

---

## 🚀 Como instalar

1. Toque no botão **Baixar o APK mais recente** acima (ou baixe `planner-latest.apk` na aba [Releases](https://github.com/DECEPTIVONN/Life-Organizer-APK/releases/tag/android-latest)).
2. Abra o arquivo baixado no Android.
3. Se o sistema pedir, permita **Instalar apps desconhecidos** para o navegador ou gerenciador de arquivos.
4. Confirme a instalação. Nas próximas atualizações, o próprio app baixa e instala a nova versão mantendo seus dados.

### Requisitos

- Android 8.0 (API 26) ou superior
- Acesso à internet apenas para atualizações e sincronização opcional

---

## 🔄 Atualizações automáticas

O APK tem um atualizador integrado:

1. O app consulta a release pública `android-latest` ao abrir, ao voltar ao primeiro plano e a cada 6 horas.
2. Quando existe uma versão mais nova, o APK é baixado em segundo plano.
3. Antes de instalar, o app confere o **SHA-256**, o **applicationId**, a **assinatura** e o **versionCode** maior que o instalado.
4. Se a assinatura ou o checksum não conferirem, a instalação é bloqueada por segurança.

> 💡 Para receber atualizações por cima da versão instalada, todos os builds deste repositório são assinados com a **mesma keystore de release**. Não desinstale o app ao atualizar — seus dados locais são preservados.

---

## 🛡️ Segurança e privacidade

- APK assinado e validado automaticamente no GitHub Actions antes de cada publicação.
- Metadados públicos (`version.json` + marcador `PLANNER_UPDATE_JSON`) com SHA-256 do arquivo.
- Seus dados ficam no dispositivo por padrão. A nuvem é opcional.
- Nenhum token ou credencial privada é embutido no repositório: tudo é injetado por **GitHub Secrets** durante o build.

---

## 🛠️ Como os builds funcionam

```mermaid
flowchart LR
    A[Push na main<br/>repositório privado] -->|repository_dispatch| B[Workflow<br/>Life-Organizer-APK]
    B --> C[Checkout do código privado]
    C --> D[Build web + Capacitor]
    D --> E[Gradle assembleRelease<br/>APK assinado]
    E --> F[Validação<br/>assinatura + versão]
    F --> G[Release android-latest<br/>APK + version.json]
    G --> H[App Android<br/>baixa e atualiza]
```

### Executar manualmente

Na aba **Actions → Build Android APK → Run workflow** você pode informar a branch, tag ou commit do repositório privado em `source_ref` (padrão: `main`).

### Secrets necessários neste repositório

| Secret | Para que serve |
| --- | --- |
| `SOURCE_REPO_TOKEN` | PAT com permissão de leitura no repositório privado de origem |
| `PLANNER_KEYSTORE_BASE64` | Keystore de release em base64 (**a mesma** do app já publicado) |
| `PLANNER_KEYSTORE_PASSWORD` | Senha da keystore |
| `PLANNER_KEY_ALIAS` | Alias da chave (padrão `planner`) |
| `PLANNER_KEY_PASSWORD` | Senha da chave |
| `VITE_SUPABASE_URL` | URL opcional do Supabase para o build |
| `VITE_SUPABASE_ANON_KEY` | Chave anônima opcional do Supabase |

### Disparo automático a partir do repositório privado

O repositório privado envia um evento `build-apk` usando o secret `APK_REPO_DISPATCH_TOKEN` (PAT com permissão de escrita em Contents neste repositório). Sem esse secret, o workflow ainda pode ser executado manualmente aqui.

### Versionamento

- `versionCode`: `100000 + número da execução` (sempre crescente e acima das builds antigas)
- `versionName`: `<versão do package.json>.<1000 + número da execução>`
- O workflow sempre lê o último `version.json` publicado para garantir que o `versionCode` nunca regrida.

---

## 🩺 Solução de problemas

| Problema | Solução |
| --- | --- |
| “App não instalado” ao atualizar | A keystore deste repositório precisa ser a mesma do build anterior. Verifique os secrets. |
| “Instalar apps desconhecidos” bloqueado | Ative a permissão para o app que está abrindo o APK (navegador/gerenciador de arquivos) ou para o Life Organizer nas configurações do Android. |
| Atualização não aparece | Abra o app → Configurações → Notificações → Atualizações do Aplicativo → Verificar atualizações. |
| Aviso de atualização continua após instalar | Feche e abra o app novamente; a partir das builds novas o estado é limpo automaticamente. |

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE).

<div align="center">

<sub>Feito com dedicação para quem quer evoluir todos os dias. 🚀</sub>

</div>
