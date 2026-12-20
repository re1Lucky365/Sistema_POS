set -euo pipefail

sudo chown -R adpbetty:adpbetty /var/lib/adpbetty-vault
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
set -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

# 1. Verify tests and manifest (create bundle if inside a Git repo)
pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

# 2. Install units, fix vault ownership, and start the scheduled verifier
sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

# 3. Verify unit syntax, schedule, and initial run
systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
Confirm everything 
seal.py
2026-12-1
adpbetty.py
no
set -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager

# Sistema_POS

Backend para un sistema POS desarrollado con ASP.NET Core (.NET 8) y Arquitectura en Capas.

---

## ☁️ Despliegue

La API se encuentra desplegada y lista para pruebas en Microsoft Azure:

🔗 **[Acceder al panel de Swagger (API en vivo)](https://web-pos-api-rafael-fxbjdxf6drcggjc2.westcentralus-01.azurewebsites.net/swagger/index.html)**

**Credenciales de prueba:**
* **Usuario:** cajero
* **Password:** cajero123

> [!WARNING]
> **Nota para usuarios de ESET NOD32 / Antivirus estrictos:** > Debido a que el entorno está desplegado en un subdominio gratuito y genérico de pruebas de Azure (`.azurewebsites.net`), algunos antivirus pueden marcar la URL temporalmente como un *falso positivo de phishing* debido a la longitud y formato del enlace por defecto. El sitio es 100% seguro. Si te aparece la advertencia en tu navegador, puedes hacer clic en **"Ignorar amenaza"** o **"Continuar al sitio"** para acceder a Swagger normalmente.
---

## 🧩 Arquitectura del Proyecto

El sistema está dividido en múltiples capas:

- `POS.Api` → API y controladores
- `POS.Application` → lógica de negocio
- `POS.Domain` → entidades y dominio
- `POS.Infrastructure` → acceso a datos
- `POS.Utilities` → utilidades
- `POS.Test` → pruebas

---

## ⚙️ Tecnologías Utilizadas

- ASP.NET Core Web API (.NET 8)
- Entity Framework Core
- SQL Server
- JWT Authentication
- Azure App Service
- Azure SQL Database

---




## 📌 Características

- Arquitectura en capas
- Autenticación JWT
- Manejo de productos y ventas
- API REST
- Integración con Azure

---



## 👨‍💻 Autor

Agustin Gonzales
