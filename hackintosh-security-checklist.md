# 🔐 Hackintosh Security Audit — PT/EN + Script

Este arquivo Markdown está pronto para subir no GitHub.  
Inclui:

- Versão **completa em Português**
- Versão **completa em Inglês**
- Um **script Bash** para rodar a auditoria automaticamente
- Passo a passo de **instalação e execução**

Índice:

- [🇧🇷 Versão em Português](#-versão-em-português)
  - [1. Visão geral](#1-visão-geral)
  - [2. Requisitos](#2-requisitos)
  - [3. Script de Auditoria (`hackintosh_security_audit.sh`)](#3-script-de-auditoria-hackintosh_security_auditsh)
  - [4. Como instalar e executar o script](#4-como-instalar-e-executar-o-script)
  - [5. O que o script verifica](#5-o-que-o-script-verifica)
  - [6. Interpretação rápida dos resultados](#6-interpretação-rápida-dos-resultados)
- [🇺🇸 English Version](#-english-version)
  - [1. Overview](#1-overview)
  - [2. Requirements](#2-requirements)
  - [3. Audit Script (`hackintosh_security_audit.sh`)](#3-audit-script-hackintosh_security_auditsh)
  - [4. How to install and run the script](#4-how-to-install-and-run-the-script)
  - [5. What the script checks](#5-what-the-script-checks)
  - [6. Quick result interpretation](#6-quick-result-interpretation)

---

## 🇧🇷 Versão em Português

### 1. Visão geral

Este documento foi pensado para a galera que usa **Hackintosh** e quer uma forma simples de:

- Conferir se as proteções nativas do macOS ainda estão ativas (Gatekeeper, XProtect, MRT, etc.)
- Ver quais **kexts** de terceiros estão carregados
- Verificar se os downloads estão sendo marcados com **quarentena**
- Rodar tudo isso com **um único script**, direto no Terminal

O objetivo não é transformar o Hackintosh em um sistema “100% blindado” (isso não existe), mas:

> **Reduzir o risco ao máximo, mantendo você consciente do estado de segurança do sistema.**

---

### 2. Requisitos

- Um Hackintosh com **macOS 14+ (Sonoma/Sequoia)**  
- Acesso ao **Terminal**  
- Usuário com permissão de **sudo** (alguns comandos leem logs do sistema)  
- Saber **copiar este script para um arquivo e executar**

Nada do que o script faz altera o sistema:  
> Ele apenas **lê informações** e imprime um relatório no Terminal.

---

### 3. Script de Auditoria (`hackintosh_security_audit.sh`)

Copie **todo o conteúdo** abaixo para um arquivo chamado `hackintosh_security_audit.sh`.

```bash
#!/bin/bash
# Hackintosh Security Audit Script
# Apenas leitura — não faz nenhuma modificação no sistema.

set -u

divider() {
  echo "------------------------------------------------------------"
}

section() {
  divider
  echo ">>> $1"
  divider
}

echo
echo "================= Hackintosh Security Audit ================="
echo "Este script NÃO faz alterações. Apenas lê e exibe informações."
echo

# 1. Gatekeeper
section "1. Gatekeeper (spctl --status)"
if command -v spctl >/dev/null 2>&1; then
  spctl --status || echo "Falha ao consultar o Gatekeeper."
else
  echo "spctl não encontrado."
fi
echo

# 2. XProtect / MRT / Config Data
section "2. XProtect / MRT / Config Data"

read_plist_version() {
  local plist_path="$1"
  local key="$2"
  if [ -r "$plist_path" ]; then
    echo "- $plist_path:"
    /usr/bin/defaults read "$plist_path" "$key" 2>/dev/null || echo "  (chave não encontrada: $key)"
  else
    echo "- $plist_path não existe ou não é legível."
  fi
}

read_plist_version "/Library/Apple/System/Library/CoreServices/XProtect.app/Contents/Info" "CFBundleShortVersionString"
read_plist_version "/Library/Apple/System/Library/CoreServices/MRT.app/Contents/Info" "CFBundleShortVersionString"
read_plist_version "/Library/Apple/System/Library/CoreServices/XProtect.bundle/Contents/Info" "CFBundleShortVersionString"

echo
echo "Últimas entradas de config-data no /var/log/install.log (pode pedir senha sudo):"
sudo grep -iE "config-data|xprotect|mrt" /var/log/install.log 2>/dev/null | tail -n 15 || echo "Nenhuma entrada encontrada (ou sem permissão)."
echo

# 3. Quarentena de Downloads
section "3. Quarentena em ~/Downloads (xattr)"
DOWNLOADS_DIR="$HOME/Downloads"

if [ -d "$DOWNLOADS_DIR" ]; then
  echo "Arquivos mais recentes em $DOWNLOADS_DIR:"
  ls -lt "$DOWNLOADS_DIR" | head -n 10 || true
  echo
  echo "Atributo com.apple.quarantine (apenas primeiras linhas):"
  /usr/bin/xattr -l "$DOWNLOADS_DIR"/* 2>/dev/null | grep -E "com.apple.quarantine|kMDItemWhereFroms" | head -n 40 || echo "Nenhum atributo de quarentena encontrado (ou erro ao ler xattr)."
else
  echo "Diretório $DOWNLOADS_DIR não encontrado."
fi
echo

# 4. SIP (System Integrity Protection)
section "4. System Integrity Protection (csrutil status)"
if command -v csrutil >/dev/null 2>&1; then
  csrutil status || echo "Falha ao consultar csrutil."
else
  echo "csrutil não disponível (normal em alguns cenários fora do Recovery)."
fi
echo

# 5. Kexts de terceiros (kmutil showloaded)
section "5. Kexts de terceiros (kmutil showloaded | grep -v com.apple)"

if command -v kmutil >/dev/null 2>&1; then
  /usr/bin/kmutil showloaded 2>/dev/null | grep -v "com.apple" || echo "Nenhum kext de terceiro encontrado ou erro ao rodar kmutil."
else
  echo "kmutil não encontrado."
fi
echo

# 6. Verificação opcional de app específico (Telegram como exemplo)
section "6. Verificar integridade de um app (ex.: /Applications/Telegram.app)"

APP_PATH="/Applications/Telegram.app"

if [ -d "$APP_PATH" ]; then
  echo ">>> codesign --verify --deep --strict --verbose=2 \"$APP_PATH\""
  /usr/bin/codesign --verify --deep --strict --verbose=2 "$APP_PATH" 2>&1 || echo "Falha na verificação de código (pode ser normal se app não for assinado)."
  echo
  echo ">>> spctl --assess --type execute --verbose \"$APP_PATH\""
  /usr/sbin/spctl --assess --type execute --verbose "$APP_PATH" 2>&1 || echo "spctl reportou rejeição ou aviso."
  echo
  echo ">>> pkgutil --file-info \"$APP_PATH\""
  /usr/sbin/pkgutil --file-info "$APP_PATH" 2>/dev/null || echo "Sem registro de pacote (normal para apps da MAS que usam apenas receipt interno)."
  echo
  echo ">>> ls -l \"$APP_PATH/Contents/_MASReceipt\""
  ls -l "$APP_PATH/Contents/_MASReceipt" 2>/dev/null || echo "Pasta _MASReceipt não encontrada (pode não ser app da App Store)."
else
  echo "App não encontrado em $APP_PATH (pule esta seção se você não usa Telegram)."
fi
echo

# 7. Resumo amigável
section "7. Resumo rápido (interpretação básica)"

echo "- Se Gatekeeper estiver 'assessments enabled'  → OK."
echo "- Se XProtect/MRT tiverem versões numéricas e houver logs de 'config-data' → OK."
echo "- Se vários arquivos em Downloads tiverem 'com.apple.quarantine' → OK."
echo "- Se SIP estiver 'unknown (Custom Configuration)' em Hackintosh com AMFIPass → esperado."
echo "- Se kexts listados forem de devs conhecidos (Acidanthera, etc.) → normalmente OK."
echo "- Se o app checado (como Telegram) estiver 'valid on disk' e 'accepted' → OK."
echo
echo "Auditoria concluída."
echo "============================================================"
echo
```

---

### 4. Como instalar e executar o script

1. **Criar o arquivo**

   No Terminal:

   ```bash
   cd ~
   nano hackintosh_security_audit.sh
   ```

   Cole **todo o script** acima, salve e saia (`Ctrl+O`, `Enter`, `Ctrl+X` no nano).

2. **Dar permissão de execução**

   ```bash
   chmod +x ~/hackintosh_security_audit.sh
   ```

3. **Executar a auditoria**

   ```bash
   ./hackintosh_security_audit.sh
   ```

   Ou, se estiver em outro diretório:

   ```bash
   bash ~/hackintosh_security_audit.sh
   ```

4. **Senha sudo**

   - Em alguns momentos o script usa `sudo` para ler `/var/log/install.log`.
   - Ele vai pedir sua senha de administrador — isso é esperado.

---

### 5. O que o script verifica

Resumo das seções:

1. **Gatekeeper**
   - Verifica se `spctl --status` retorna `assessments enabled`.

2. **XProtect / MRT / Config Data**
   - Lê versões em:
     - `XProtect.app`
     - `MRT.app`
     - `XProtect.bundle`
   - Mostra últimos logs de `config-data`, `xprotect` e `mrt`.

3. **Quarentena em Downloads**
   - Lista arquivos recentes em `~/Downloads`
   - Mostra `com.apple.quarantine` e `kMDItemWhereFroms` (origem do download).

4. **SIP (System Integrity Protection)**
   - Exibe `csrutil status`.
   - Em Hackintosh com AMFIPass, é normal aparecer `unknown (Custom Configuration)`.

5. **Kexts de terceiros**
   - Usa `kmutil showloaded | grep -v com.apple` para listar apenas kexts não nativos.

6. **Integridade de um app (Telegram como exemplo)**
   - `codesign --verify --deep --strict`
   - `spctl --assess --type execute`
   - `pkgutil --file-info`
   - Verifica `_MASReceipt` (caso seja app da App Store).

7. **Resumo rápido**
   - Relembra o que é considerado “OK” em cenário Hackintosh.

---

### 6. Interpretação rápida dos resultados

- ✅ **Gatekeeper ativo**
  - Saída: `assessments enabled`
  - Significa que o macOS ainda inspeciona apps novos.

- ✅ **XProtect/MRT com versões e logs recentes**
  - Indica que o sistema está recebendo updates de segurança silenciosos.

- ✅ **Arquivos com `com.apple.quarantine` em Downloads**
  - Confirma que a proteção de downloads está viva.

- ⚠️ **SIP customizado em Hackintosh**
  - Não é bug — é o preço de rodar macOS em hardware não suportado.
  - Mais importante é: você confia nos kexts que carregou?

- ⚠️ **Kexts desconhecidos**
  - Se aparecer algum kext de dev/site que você não reconhece, investigue.

- ✅ **App (Telegram ou outro) com:**
  - `valid on disk`
  - `satisfies its Designated Requirement`
  - `accepted`
  - Então a assinatura está íntegra.

---

## 🇺🇸 English Version

### 1. Overview

This repository file provides a **ready-to-use Hackintosh security audit**:

- One **Bash script** to run most checks in one go  
- Focus on **native macOS protections** (Gatekeeper, XProtect, MRT, quarantine)  
- Listing of **third-party kexts**  
- Optional **per-app integrity check** (example: Telegram.app)

It is **read-only**: it does not change system settings.

---

### 2. Requirements

- Hackintosh running **macOS 14+ (Sonoma/Sequoia)**
- Access to **Terminal**
- User with **sudo** privileges (to read system logs)
- Ability to create and run a `.sh` script

---

### 3. Audit Script (`hackintosh_security_audit.sh`)

> The script is exactly the same as shown in the Portuguese section.  
> You only need to copy it once — it is fully bilingual in output comments.

(See the full Bash script above.)

---

### 4. How to install and run the script

1. **Create the file**

   ```bash
   cd ~
   nano hackintosh_security_audit.sh
   ```

   Paste the whole Bash script, save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

2. **Make it executable**

   ```bash
   chmod +x ~/hackintosh_security_audit.sh
   ```

3. **Run the audit**

   ```bash
   ./hackintosh_security_audit.sh
   ```

   Or:

   ```bash
   bash ~/hackintosh_security_audit.sh
   ```

4. **sudo password**

   - The script will call `sudo` when reading `/var/log/install.log`.
   - You will be prompted for your admin password — this is expected.

---

### 5. What the script checks

1. **Gatekeeper**
   - Runs `spctl --status`
   - Expected: `assessments enabled`.

2. **XProtect / MRT / Config Data**
   - Reads versions from:
     - `XProtect.app`
     - `MRT.app`
     - `XProtect.bundle`
   - Shows last `config-data`, `xprotect`, `mrt` entries from `install.log`.

3. **Downloads quarantine**
   - Lists recent files in `~/Downloads`
   - Displays `com.apple.quarantine` and `kMDItemWhereFroms`.

4. **System Integrity Protection (SIP)**
   - Runs `csrutil status`
   - On Hackintosh with AMFIPass, `unknown (Custom Configuration)` is expected.

5. **Third-party kexts**
   - Uses `kmutil showloaded | grep -v com.apple` to show non-Apple kexts only.

6. **Per-app integrity check (Telegram example)**
   - `codesign --verify --deep --strict --verbose=2`
   - `spctl --assess --type execute --verbose`
   - `pkgutil --file-info`
   - Looks for `_MASReceipt` folder for Mac App Store apps.

7. **Quick summary**
   - Prints a human-friendly interpretation at the end.

---

### 6. Quick result interpretation

- ✅ **Gatekeeper enabled**
  - `assessments enabled` → macOS still inspects newly added apps.

- ✅ **XProtect / MRT present and versioned**
  - Indicates that security data updates are installed.

- ✅ **Downloads show quarantine attributes**
  - Confirms that Gatekeeper and quarantine are active.

- ⚠️ **Custom SIP status on Hackintosh**
  - Normal when using AMFIPass or similar kexts.
  - Real question: do you trust the kexts you loaded?

- ⚠️ **Unknown third-party kexts**
  - If you see vendor names or bundle IDs you don’t recognize → investigate.

- ✅ **App integrity (example: Telegram)**
  - `valid on disk`, `satisfies its Designated Requirement`, `accepted`
  - Means code signature is intact.

---

> Sinta-se à vontade para adaptar este README, trocar o app de exemplo,  
> e transformar o script em parte de um toolkit maior de Hackintosh para o seu time/comunidade.
