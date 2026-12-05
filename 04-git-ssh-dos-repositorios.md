# 04 - Git, Autenticación SSH y Dos Repositorios Independientes

## 1. Arquitectura de carpetas sin conflictos

Para mantener el código fuente y la documentación en repositorios separados sin que Git los mezcle, las carpetas deben ser **hermanas** (al mismo nivel), nunca una dentro de la otra:

```text
00 best spanish/
├── bestspanish/   --> .git propio (remoto: garciadecastro/bestspanish)
└── guia/          --> .git propio (remoto: garciadecastro/bestspanish-guia)
```

## 2. Identidad y Llave SSH (Teresa)

GitHub exige autenticación mediante clave SSH o Token. La clave generada identifica a la computadora ante toda la cuenta de GitHub (sirve para todos los repositorios):

```bash
# Identidad local de los commits
git config --global user.name "garciadecastro"
git config --global user.email "carlosgarciadecastro@gmail.com"

# Generación de llave Ed25519 (Enter 3 veces para ruta por defecto y sin passphrase)
ssh-keygen -t ed25519 -C "carlosgarciadecastro@gmail.com"

# Mostrar clave pública para copiarla en GitHub (Settings -> SSH and GPG keys)
cat ~/.ssh/id_ed25519.pub

# Verificar conexión
ssh -T git@github.com
```

## 3. Flujo diario de sincronización

Ejecutar siempre **dentro de la carpeta correspondiente** (`bestspanish` o `guia`):

```bash
# Al empezar (traer cambios si trabajaste en otra máquina)
git pull

# Al terminar (guardar y subir)
git add .
git commit -m "tipo: descripción breve del cambio"
git push
```
